# 01 GameObject, Component, Layer 프레임워크

[← README](../README.md) | [다음: 02 Scene 전환 시 오브젝트 유지](02-scene.md)

기술: Engine DLL, Prototype Component, Layer, LayerMask, CRenderer

Unity의 GameObject, Component 구조에 착안해 Engine과 Client를 나눴습니다. Engine에는 Layer 번호와 Component 틀, 생명주기만 두고, 게임에 관한 이름과 기능은 Client가 등록해 구체화합니다.

## GameObject와 Component

GameObject는 Component를 담는 틀이고, 오브젝트가 무엇인지는 붙인 Component로 정해집니다. Transform으로 위치를, Texture로 모습을, Rect, Sphere Collider로 충돌 범위를 갖고, GameObject는 Update와 LateUpdate마다 자기 Component를 차례로 갱신합니다. Engine Component는 enum으로 Prototype을 복제해 붙이고, Client가 만든 Component는 문자열 태그로 Prototype Manager에 등록해 두면 Add_Component에 태그를 넘겨 똑같이 붙일 수 있습니다. 그래서 전투 수치나 이동처럼 게임에만 필요한 기능은 클라이언트 개발자가 Engine을 고치지 않고 Client Component로 직접 작성해 적용할 수 있게 했습니다.

<details>
<summary>Engine Component, 커스텀 Component 추가 코드</summary>

```cpp
// Engine/Header/CGameObject.h: 태그 종류만 다른 두 함수
template <typename T>
T* Add_Component(COMPONENTID eID, const wstring& wsComponentKey, PROTOTYPE_COMPONENT eComponentTag);   // Engine Component
template <typename T>
T* Add_Component(COMPONENTID eID, const wstring& wsComponentKey, const wstring& wsComponentTag);       // 커스텀 Component

// Client/Code/CBossDesert.cpp
m_pColCom = Add_Component<CRectCollider>(ID_DYNAMIC, L"Collider_Com", RECT_COLLIDER);
m_pCombatStats = Add_Component<CCombatStats>(ID_DYNAMIC,
    n_wsCombatStat, CDataManager::Get_ClientPrototypeTag(COMBAT_STATS));
```

</details>

코드: [CGameObject.h](../Engine/Header/CGameObject.h), [CBossDesert.cpp](../Client/Code/CBossDesert.cpp)

## Layer

Engine의 Layer는 LAYER0~15 번호만 있고 이름이 없습니다. Scene은 준비할 때 16개를 모두 만들어 두고, Client가 번호마다 Player, Monster, UI 같은 이름을 붙이면 이후에는 이름으로 찾습니다. 이름과 번호 변환은 CLayerHelper가 맡아서 Engine 코드에는 Client의 Layer 구성이 들어가지 않습니다.

오브젝트가 Layer에 들어가면 그 Layer의 비트와 이름, 오브젝트 키가 오브젝트의 LayerMask에 적히고, LayerMask 값을 충돌 필터와 Scene 전환 때 캐시 복원이 그대로 씁니다. Scene은 Update, LateUpdate, Render를 Layer 번호 순서로 돌리고, Layer는 Update 중에 Destroy 표시가 붙은 오브젝트를 목록에서 빼고 해제합니다.

## LayerMask 충돌 필터

충돌 대상도 Layer로 거릅니다. GameObject마다 있는 LayerMask에 오브젝트의 Layer 비트(eLayerID)와 반응할 Layer 비트를 모은 iMask가 들어 있습니다. iMask는 처음에 16개를 모두 켠 0xFFFF이고, Client가 Add_Mask, Sub_Mask에 Layer 이름을 넘기면 CLayerHelper가 이름을 비트로 바꿔 켜고 끕니다. 보스방 벽은 Ease_Mask로 비운 뒤 Player와 Monster만 켜 두어, 다른 벽이나 환경 오브젝트와는 판정하지 않습니다.

충돌 검사에서는 Collider 쌍마다 두 방향을 따로 거릅니다. A의 iMask에 B의 Layer 비트가 켜져 있을 때만 A 쪽에서 판정해 A의 On_Collision을 부르고, B 쪽은 B의 iMask로 다시 확인합니다. 비트 AND 한 번에서 걸러진 쌍은 Rect, Sphere 거리 계산까지 가지 않습니다. 통과한 쌍은 도형 판정 뒤 지난 프레임의 겹침 목록과 비교해 Enter, Stay, Exit를 보냅니다.

<details>
<summary>LayerMask 필터, 충돌 검사 코드</summary>

```cpp
// Engine/Code/TagLayerMask.cpp
void TagLayerMask::Add_Mask(const wstring& wsLayerTag)
{
    LAYERID eID = CLayerHelper::GetInstance()->GetLayerIDByName(wsLayerTag);   // Layer 이름 → Layer 비트
    if ((iMask & eID) == 0)
        iMask += eID;
}
// Sub_Mask는 같은 방식으로 비트를 끄고, Ease_Mask는 iMask를 0으로 비움

// Engine/Code/CCollisionManager.cpp
void CCollisionManager::Update_Collision()
{
    for (_uint i = 0; i < iColSize; ++i)
    {
        CCollider* pSrc = m_vecCollider[i];
        if (pSrc == nullptr || pSrc->Get_Owner() == nullptr) continue;
        if (pSrc->Is_Destroy()) continue;                               // 삭제 예정 이면 넘김
        if (pSrc->Is_Enable() == false) continue;                       // 활성 상태 확인

        for (_uint j = i + 1; j < iColSize; ++j)
        {
            // ... pDst도 같은 검사

            // Dst가 충돌 대상이면
            if ((tSrcMask.iMask & tDstMask.eLayerID) != 0)
            {
                bSrcCol = pSrc->Check_Collision(pDst);              // Mask를 통과한 쌍만 도형 판정

                if (bSrcCol)
                {
                    if (pSrc->Is_Overlapped(pDst)) // 이전 충돌 맴버
                        pSrc->Set_Collision({ pDstOwner, pDst, STAY_COL });
                    else                           // 첫 충돌 맴버
                    {
                        pSrc->Add_OverlapMember(pDst);
                        pSrc->Set_Collision({ pDstOwner, pDst, ENTER_COL });
                    }
                }
                else
                {
                    // ...
                    if (pSrc->Is_Overlapped(pDst))
                    {
                        pSrc->Set_Collision({ pDstOwner, pDst , EXIT_COL });
                        pSrc->Release_OverlapMember(pDst);
                        bSrcCol = true;
                    }
                }
            }

            // Src가 충돌 대상이면: pDst 쪽도 같은 순서로 판정
            // ...

            // 양쪽 판정이 끝난 뒤 콜백
            if (bSrcCol) pSrcOwner->On_Collision(pSrc->Get_Collision());
            if (bDstCol) pDstOwner->On_Collision(pDst->Get_Collision());
        }
    }
}
```

</details>

코드: [TagLayerMask.cpp](../Engine/Code/TagLayerMask.cpp), [CCollisionManager.cpp](../Engine/Code/CCollisionManager.cpp)

## 프레임 실행 순서

한 프레임은 CMainApp이 입력, Scene Update, 충돌 검사, LateUpdate, Render 순서로 돌립니다. Scene Update는 Layer에서 GameObject, Component로 내려가며 갱신하고, 갱신 중에 그릴 오브젝트는 스스로 렌더 그룹에 등록합니다. Render에서는 Priority, NonAlpha, Alpha, UI 그룹 순서로 그리고, Alpha 그룹은 카메라에서 먼 것부터 정렬해 그립니다. 삭제 표시가 붙은 오브젝트는 렌더 그룹에 들어가지 않고, 렌더링이 끝나면 예약해 둔 Scene 교체를 실행합니다.

<details>
<summary>프레임 실행 순서, Update, Render 코드</summary>

```cpp
// Client/Code/CMainApp.cpp: 한 프레임의 순서
_int CMainApp::Update_MainApp(const _float fDeltaTime)
{
    Engine::CDInputManager::GetInstance()->Update_InputDev();
    m_pManageClass->Update_Scene(fDeltaTime);                   // Scene → Layer → GameObject → Component
    Engine::CCollisionManager::GetInstance()->Update_Collision();
    return 0;
}

void CMainApp::LateUpdate_MainApp(const _float fDeltaTime)
{
    m_pManageClass->LateUpdate_Scene(fDeltaTime);
    CFadeManager::GetInstance()->Check_FadeEnd_Event();
}

void CMainApp::Render_MainApp()
{
    // ...
    m_pManageClass->Render_Scene(m_pGraphicDevice);            // 렌더 그룹 → PendingEvent
    // ...
}

// Engine/Code/CScene.cpp: Layer 번호 순서대로 갱신
_int CScene::Update_Scene(const _float fTimeDelta)
{
    for (_uint16 i = LAYER0; i != LAYER_NONE; i = i << 1)
        m_umLayer[i]->Update_Layer(fTimeDelta);
    return 0;
}

// Engine/Code/CLayer.cpp: Destroy 표시가 붙은 오브젝트는 여기서 빠지고 해제
for (auto iterObj = pair.second.begin(); iterObj != pair.second.end(); )
{
    iResult = (*iterObj)->Update_GameObject(fTimeDelta);       // Destroy 표시면 0이 아닌 값
    if (iResult)
    {
        CGameObject* pObj = *iterObj;
        iterObj = pair.second.erase(iterObj);
        Safe_Release(pObj);
        continue;
    }
    ++iterObj;
}

// Engine/Code/CGameObject.cpp: 붙어 있는 Component를 차례로 갱신
_int CGameObject::Update_GameObject(const _float fTimeDelta)
{
    for (size_t i = 0; i < ID_END; ++i)
        for (auto iter = m_umComponent[i].begin(); iter != m_umComponent[i].end(); )
        {
            if (m_bIsDestroy)
                iter->second->Set_Destroy();                    // Component에도 삭제 표시
            iResult = iter->second->Update_Component(fTimeDelta);
            // ...
        }
    return m_bIsDestroy;
}

// Engine/Code/CRenderer.cpp: Update 중에 등록된 렌더 그룹을 순서대로 그림
void CRenderer::Add_RenderGroup(RENDERID eID, CGameObject* pGameObject)
{
    // ...
    if (pGameObject->Is_Destroy()) return;                     // 삭제 예정이면 그리지 않음
    m_RenderGroup[eID].push_back(pGameObject);
    pGameObject->AddRef();
}

void CRenderer::Render_GameObject(LPDIRECT3DDEVICE9& pGraphicDev)
{
    Render_Priority(pGraphicDev);
    Render_NonAlpha(pGraphicDev);
    Render_Alpha(pGraphicDev);                                  // 카메라에서 먼 것부터 정렬
    Render_UI(pGraphicDev);
    Clear_RenderGroup();
}
```

</details>

코드: [CMainApp.cpp](../Client/Code/CMainApp.cpp), [CLayer.cpp](../Engine/Code/CLayer.cpp), [CGameObject.cpp](../Engine/Code/CGameObject.cpp), [CRenderer.cpp](../Engine/Code/CRenderer.cpp)
