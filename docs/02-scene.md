# 02 Scene 전환 시 오브젝트 유지

[← README](../README.md) | [이전: 01 GameObject, Component, Layer 프레임워크](01-framework.md) | [다음: 03 사막 던전 보스](03-desert-boss.md)

기술: Destroy, DontDestroySceneLoad, 참조 카운트, PendingEvent

타이틀, 마을, 던전은 각각 Scene이고, Scene을 바꾸면 이전 Scene의 Layer와 오브젝트가 모두 해제됩니다. 그런데 Player와 인벤토리, HP Bar, 무기, 코인 UI는 마을에서 던전으로 넘어가도 체력과 아이템을 그대로 이어 써야 했습니다. 반대로 화살과 보스 투사체는 맞는 순간 충돌 콜백 안에서 스스로 Destroy를 부르는데, 콜백이 실행되는 동안 CCollisionManager는 아직 Collider 목록을 돌고 있습니다.

두 경우를 Client에서 직접 처리하면, 팀원마다 Scene이 바뀔 때 오브젝트를 새 Layer로 옮기고 Collider를 다시 등록하거나 콜백 안에서 지워도 되는 시점을 따로 챙겨야 합니다. 그래서 지울 때는 Destroy, 남길 때는 DontDestroySceneLoad 하나만 부르면 나머지는 Engine이 맡게 했습니다.

## Update에서 지울 오브젝트

Destroy는 삭제 표시만 하고, 해제는 Layer가 Update를 돌다 삭제 표시를 확인할 때 합니다. 그래서 충돌 콜백 안에서 불러도 돌고 있는 목록이 바뀌지 않고, 삭제 표시가 붙은 오브젝트는 해제 전까지 렌더 목록에 들어가지 않습니다.

## Scene 교체 때 남길 오브젝트

남길 오브젝트는 참조 카운트로 가립니다. DontDestroySceneLoad로 캐시에 넣은 오브젝트는 캐시가 참조 하나를 쥐고 있어서, Set_Scene이 이전 Scene의 Layer를 해제해도 남습니다. 이어서 Load_CacheObject가 Init_Layer로 적어 둔 Layer 이름과 키로 새 Layer에 넣고, 비워진 충돌 목록에 Rect, Sphere Collider를 다시 등록합니다.

DontDestroySceneLoad: 캐시가 참조 보유 → Set_Scene: 이전 Layer가 참조를 놓음 → 캐시 참조가 남은 오브젝트만 생존 → Load_CacheObject: 새 Layer, 충돌 목록 등록

<details>
<summary>오브젝트 유지, 캐시 복원, Collider 재등록 코드</summary>

```cpp
// Engine/Header/CGameObject.h: 오브젝트를 지우거나 넘기는 정적 함수 두 개
static void Destroy(CGameObject* pObj) { pObj->Set_Destroy(); }  // 파괴할 오브젝트로 변경 다음 업데이트에 제거
static void DontDestroySceneLoad(CGameObject* pObj);             // 해당 오브젝트를 캐시 등록하여 다음씬에 재사용

// Engine/Code/CGameObject.cpp
void CGameObject::DontDestroySceneLoad(CGameObject* pObj)
{
    CManagement::GetInstance()->Add_CacheObject(pObj);
}

// Engine/Code/CManagement.cpp: 이전 Scene 해제 → 캐시 오브젝트를 새 Scene으로
HRESULT CManagement::Set_Scene(CScene* pScene)
{
    if (pScene == nullptr) return E_FAIL;
    Safe_Release(m_pCurScene);      // 각 Layer가 오브젝트 참조를 놓음
    m_pCurScene = pScene;
    Load_CacheObject();
    return S_OK;
}

// Engine/Code/CLayer.cpp
void CLayer::Free()
{
    // ...
    for (auto& pObj : pair.second)
        Safe_Release(pObj);         // 참조가 0이 된 오브젝트만 실제로 해제, 캐시가 쥔 오브젝트는 남음
}

// Engine/Code/CScene.cpp
HRESULT CScene::Ready_Scene()
{
    // ...
    CCollisionManager::GetInstance()->Clear_CollisionGroup();       // 기존 충돌 멤버 제거
    // ...
}

// Engine/Code/CManagement.cpp
void CManagement::Load_CacheObject()
{
    for (auto& pObj : m_usetCacheObject)
    {
        CLayer* pTargetLayer = m_pCurScene->Get_Layer(pObj->Get_Object_LayerMask().wsLayerTag);

        pTargetLayer->Add_GameObject(pObj->Get_Object_LayerMask().wsObjectKey, pObj);
        pObj->AddRef();

        vector<CComponent*> refRectColliders;
        pObj->Get_Components(ID_DYNAMIC, RECT_COLLIDER, refRectColliders);
        for (auto rectCol : refRectColliders)
            CCollisionManager::GetInstance()->Add_Collider(static_cast<CCollider*>(rectCol));

        // ... SPHERE_COLLIDER도 같은 방식으로 다시 등록
    }
}

CGameObject* CManagement::Get_Object(const wstring& wsLayerTag, const wstring& wsObjTag)
{
    // ... 현재 Scene의 Layer에서 먼저 찾고
    if (iter == itEnd) {
        for (auto& cache : m_usetCacheObject)
        {
            if (cache->Get_Object_LayerMask().wsObjectKey == wsObjTag
                && cache->Get_Object_LayerMask().wsLayerTag == wsLayerTag)
                return cache;
        }
        return nullptr;
    }
    return iter->second.front();
}
```

</details>

코드: [CManagement.cpp](../Engine/Code/CManagement.cpp), [CGameObject.h](../Engine/Header/CGameObject.h)

## Scene 교체 시점

Scene 교체는 PendingEvent에 예약해 렌더링이 끝난 뒤 실행합니다. Trigger나 버튼도 Scene 안의 오브젝트라 Update 중에 바로 바꾸면 돌고 있는 자기 Scene을 지우기 때문입니다. Fade_In이 화면을 다 덮은 프레임에 예약된 교체가 실행되고, 새 Scene에서 Fade_Out으로 다시 밝아집니다.

- [시연 영상: 마을 → 던전 전환](https://www.youtube.com/watch?v=h-GAey4My9A&t=591s): 마을에서 Fade_In으로 어두워지고, 다 덮인 뒤 던전 Scene에서 다시 밝아집니다(시연 영상 9:51~9:53).

<details>
<summary>PendingEvent, Fade 코드</summary>

```cpp
// Engine/Code/CManagement.cpp
void CManagement::Render_Scene(LPDIRECT3DDEVICE9 pGraphicDev)
{
    CRenderer::GetInstance()->Render_GameObject(pGraphicDev);
    m_pCurScene->Render_Scene();

    // 렌더링이 끝난 뒤 예약된 Scene 교체, 구조 변경을 한꺼번에 실행
    for_each(m_vecPendingEvent.begin(), m_vecPendingEvent.end(),
        [](function<void()>& e) -> void { if (e) e(); });

    Release_PendingEvent();
}

// Client/Code/CFadeManager.cpp
void CFadeManager::Check_FadeEnd_Event()
{
    if (m_pFadeUI->Is_Fading_End())
    {
        if (m_AfterEventlist.empty()) return;

        // Fade가 끝난 프레임에 넘겨받은 함수를 PendingEvent로 넘긴다
        CManagement::GetInstance()->Add_PendingEvent(m_AfterEventlist.front());
        m_AfterEventlist.pop_front();
    }
}
```

</details>

코드: [CManagement.cpp](../Engine/Code/CManagement.cpp), [CFadeManager.cpp](../Client/Code/CFadeManager.cpp)

---

[← README](../README.md) | [이전: 01 GameObject, Component, Layer 프레임워크](01-framework.md) | [다음: 03 사막 던전 보스](03-desert-boss.md)
