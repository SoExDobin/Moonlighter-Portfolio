# Moonlighter 모작 — 담당 코드 기술 문서

《Moonlighter》를 DirectX 9 자체 엔진으로 옮긴 5인 팀 학습용 모작(2025.11.14 ~ 12.22)에서 제가 맡은 코드를 모은 공개본입니다. 원본은 팀 비공개 저장소 `Moonlighter-DX9`의 `develop`(`40e6c13`)이고, 파일 경로는 원본과 같습니다.

- **[포트폴리오 페이지](https://soexdobin.xyz/projects/moonlighter/?ref=github)**: 문제, 판단, 결과를 먼저 보는 요약본
- **[시연 영상 (YouTube)](https://www.youtube.com/watch?v=h-GAey4My9A)**

이 문서는 포트폴리오 페이지와 같은 장 순서로 구조, 실행 흐름, 핵심 함수를 설명합니다. 페이지에서 궁금한 장이 있으면 이 문서의 같은 번호 장을 읽으면 됩니다.

## 목차

| 장 | 내용 | 시작할 코드 |
| --- | --- | --- |
| [01 GameObject, Component, Layer 프레임워크](#01-gameobject-component-layer-프레임워크) | Component 조립, 이름 없는 Engine Layer, LayerMask 충돌 필터, 프레임 실행 순서 | [CGameObject.h](Engine/Header/CGameObject.h), [CMainApp.cpp](Client/Code/CMainApp.cpp) |
| [02 사막 던전 보스 CBossDesert](#02-사막-던전-보스-cbossdesert) | 머리 궤적을 따라가는 몸체 네 개, 벽 회전, 몸체별 공격 선택 | [CBossDesert.cpp](Client/Code/CBossDesert.cpp) |
| [03 오브젝트 생명주기와 DontDestroy 재사용](#03-오브젝트-생명주기와-dontdestroy-재사용) | Destroy는 삭제 표시, Scene 교체 때는 참조 카운트와 캐시로 남길 것을 가림 | [CManagement.cpp](Engine/Code/CManagement.cpp), [CLayer.cpp](Engine/Code/CLayer.cpp) |
| [04 Collider 참조 해제와 Sphere, Rect 판정](#04-collider-참조-해제와-sphere-rect-판정) | 해제되는 Collider가 스스로 목록에서 빠지고, 최근접점으로 구와 상자 판정 | [CCollisionManager.cpp](Engine/Code/CCollisionManager.cpp) |

---

## 01 GameObject, Component, Layer 프레임워크

Unity의 GameObject, Component 구조에 착안해 Engine과 Client를 나눴습니다. Engine에는 Layer 번호와 Component 틀, 생명주기만 두고, 게임에 관한 이름과 기능은 Client가 등록해 구체화합니다.

### GameObject와 Component

```cpp
// CBossDesert::Ready_EntityComponent
// Engine Component: enum으로 Prototype을 복제해 붙임
m_pColCom = Add_Component<CRectCollider>(ID_DYNAMIC, L"Collider_Com", RECT_COLLIDER);
// Client Component: Prototype Manager에 문자열 태그로 등록해 두고 같은 방식으로 붙임
m_pMovement = Add_Component<CBoss3HeadMovement>(ID_DYNAMIC, n_wsMovement,
	CDataManager::Get_ClientPrototypeTag(BOSS3_HEAD_MOVEMNET));
```

- `CGameObject::Add_Component`는 `PROTOTYPE_COMPONENT` enum을 받는 판과 문자열 태그를 받는 판 두 가지입니다. 그래서 전투 수치나 이동처럼 게임에만 필요한 기능은 Engine을 고치지 않고 Client Component로 작성해 붙입니다.
- GameObject는 Update와 LateUpdate마다 자기 Component를 차례로 갱신합니다.
- 작성 예제: `CTmpCustomComponent`, `CExampleObject`, `CExampleManager`

### 이름 없는 Engine Layer와 `CLayerHelper`

Engine의 Layer는 `LAYER0`~`LAYER15` 번호만 있습니다. Scene은 준비할 때 16개를 모두 만들어 두고, Client가 번호마다 Player, Monster, UI 같은 이름을 붙이면 이후에는 이름으로 찾습니다. 이름과 번호 변환은 `CLayerHelper`가 맡아, Engine 코드에는 Client의 Layer 구성이 들어가지 않습니다.

오브젝트가 Layer에 들어가면(`Init_Layer`) Layer 비트, Layer 이름, 오브젝트 키가 오브젝트의 `LayerMask`에 적히고, 이 값을 충돌 필터와 Scene 전환 때 캐시 복원이 그대로 씁니다.

### LayerMask 충돌 필터: `TagLayerMask`

```cpp
typedef struct ENGINE_DLL TagLayerMask
{
	LAYERID  eLayerID = LAYER_NONE;   // 자기 Layer 비트
	_uint16  iMask    = 0xFFFF;       // 반응할 Layer 비트 (기본: 16개 모두)
	void Add_Mask(const std::wstring& wsLayerTag);
	void Sub_Mask(const std::wstring& wsLayerTag);
	void Ease_Mask();                 // iMask = 0
	// ...
} LayerMask;
```

- Client는 Layer 이름으로 `Add_Mask`, `Sub_Mask`를 부르고, `CLayerHelper`가 이름을 비트로 바꿉니다. 보스방 벽은 `Ease_Mask`로 비운 뒤 Player와 Monster만 켜, 다른 벽이나 환경 오브젝트와는 판정하지 않습니다.
- `CCollisionManager::Update_Collision`은 Collider 쌍마다 `(src.iMask & dst.eLayerID) != 0`일 때만 src 쪽에서 판정하고, 반대 방향은 dst의 iMask로 따로 확인합니다. 비트 AND에서 걸러진 쌍은 도형 계산까지 가지 않고, 한쪽만 반응하는 관계도 Mask만으로 만들 수 있습니다.
- 통과한 쌍은 도형 판정 뒤 지난 프레임의 겹침 목록과 비교해 Enter, Stay, Exit를 `On_Collision`으로 보냅니다. 피해를 받을지 밀려날지는 오브젝트가 정합니다.

### 프레임 실행 순서: `CMainApp`

```text
Update
  1. CDInputManager::Update_InputDev
  2. CManagement::Update_Scene        Scene → Layer(번호 순) → GameObject → Component
                                      그릴 오브젝트는 이때 스스로 렌더 그룹에 등록
  3. CCollisionManager::Update_Collision
  4. CManagement::LateUpdate_Scene
  5. CFadeManager::Check_FadeEnd_Event
Render
  6. CManagement::Render_Scene        CRenderer: Priority → NonAlpha → Alpha(먼 것부터 정렬) → UI
                                      그 뒤 예약된 PendingEvent(Scene 교체) 실행
```

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| `Engine/Header/CGameObject.h`, `Engine/Code/CGameObject.cpp` | Component 목록, `Add_Component`, `Destroy`, `DontDestroySceneLoad`, `Init_Layer` |
| `Engine/Code/CPrototypeManager.cpp` | Engine enum, Client 문자열 태그 Prototype 등록과 복제 |
| `Engine/Code/CScene.cpp`, `Engine/Code/CLayer.cpp` | Layer 16개 생성, 번호 순 갱신 |
| `Engine/Header/CLayerHelper.h`, `Engine/Code/CLayerHelper.cpp` | Layer 이름 ↔ 번호 변환 |
| `Engine/Header/TagLayerMask.h`, `Engine/Code/TagLayerMask.cpp` | LayerMask와 `Add_Mask`, `Sub_Mask`, `Ease_Mask` |
| `Engine/Code/CCollisionManager.cpp` | `Update_Collision`: Mask 필터, 도형 판정, Enter, Stay, Exit |
| `Engine/Code/CRenderer.cpp` | 렌더 그룹 순서, Alpha 거리 정렬, UI 정렬 |
| `Client/Code/CMainApp.cpp` | 프레임 실행 순서 |

---

## 02 사막 던전 보스 CBossDesert

머리와 몸체 네 개가 한 줄로 이어져 방 안을 도는 보스입니다. 머리인 `CBossDesert`가 몸체 목록을 들고 이동, 공격, 체력을 관리합니다.

```text
CBossDesert (머리)
  ├─ CBoss3HeadMovement     이동, 회전 Component
  ├─ CWallChecker           앞뒤, 좌우 벽 감지
  ├─ 머리 궤적 deque         Record_HeadTrail
  └─ 몸체 목록              CBoss3CircleBody, SquareBody, TriangleBody, DiamondBody (공통 CBoss3Body)
       └─ 몸체별 공격        CBossDesertProjectile 1~3, CBossDesertLavaField, CFireMob
```

### 궤적 추종: `Record_HeadTrail`, `Apply_TrainBody`

- 머리가 `m_fRecordStep`(0.35) 움직일 때마다 위치를 deque에 넣습니다.
- 몸체 사이 간격 `m_fBodySpacing`(4)을 기록 간격으로 나눈 점 수(`PointsPerSegment`, 11)를 써서, 몸체 i는 (i + 1) × 11번째 점을 따라갑니다. 머리를 바로 쫓지 않으므로 모서리에서도 머리가 지나간 길을 그대로 밟습니다.
- 부서진 몸체는 `LateUpdate_GameObject`에서 목록에서 빠지고, 남은 몸체는 매 프레임 지금의 목록 순서로 목표 점을 다시 받습니다. 그래서 뒤의 몸체가 한 칸 앞 점을 목표로 삼아 빈자리를 메우고, 간격의 두 배 넘게 벌어지면 2.5배 속도(`catchMul`)로 따라붙습니다.

### 벽 회전: `CheckWall`

머리 앞뒤, 좌우의 `CWallChecker` 판정 상자로 벽을 찾습니다. 모서리에서는 90°, 앞만 막히면 90°나 45°로 돌고, 회전을 여러 프레임에 나눠 적용해 궤적이 곡선으로 남습니다.

### 공격 선택: `Attack`

모든 몸체가 준비됐을 때 0부터 남은 몸체 수까지 무작위로 뽑습니다. 0이면 Body Light, 나머지는 뽑힌 번호 몸체의 공격입니다.

| 공격 | 내용 |
| --- | --- |
| Body Light (`Check_LightAttack`) | 머리가 멈추고 몸체들이 피해 영역을 켠 채 벽 법선으로 진행 방향을 반사하며 튕기다가, 끝나면 빠른 속도로 줄에 돌아옴 |
| 회전 탄막 | 쏘는 방향을 돌려 가며 뿌림 |
| 원형 탄막 | 10° 간격 36발을 세 번 |
| 용암 장판 (`CBossDesertLavaField`) | 투사체가 떨어진 자리에 10초 동안 남음 |
| 불 몬스터 (`CFireMob`) | 떨어진 자리에서 Player가 다가오거나 10초가 지나면 터짐 |

### 그룹 HP, 사운드

`CBossDesertHPBar`는 머리와 몸체 체력을 합쳐 보여 주고(`Init_GroupHP`), 몸체가 남아 있는 동안 머리는 무적입니다. 이동, 투사체, 사망 소리는 FMOD(`CSoundManager`)로 냅니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| `Client/Code/CBossDesert.cpp` | 상태, 궤적 기록과 몸체 배치, 벽 회전, 공격 선택, 사망 |
| `Client/Code/CBoss3HeadMovement.cpp` | 머리 이동, 회전 Component |
| `Client/Code/CWallChecker.cpp` | 벽 감지 판정 상자 |
| `Client/Code/CBoss3Body.cpp`, `CBoss3*Body.cpp` | 몸체 공통 동작과 몸체별 공격. `CBoss3CircleBody`에 Body Light 반사 |
| `Client/Code/CBossDesertProjectile*.cpp`, `CBossDesertLavaField.cpp`, `CFireMob.cpp` | 투사체, 용암 장판, 불 몬스터 |
| `Client/Code/CBossDesertHPBar.cpp` | 그룹 HP Bar |
| `Client/Code/CBoss3IntroCover.cpp` | 보스 등장 연출 |

---

## 03 오브젝트 생명주기와 DontDestroy 재사용

타이틀, 마을, 던전, 보스방은 각각 Scene이고, Scene을 바꾸면 이전 Scene의 Layer와 오브젝트가 모두 해제됩니다. 그런데 Player, 인벤토리, HP Bar, 무기, 코인 UI는 다음 Scene에서도 그대로 이어 써야 했습니다. 반대로 화살과 보스 투사체는 충돌 콜백 안에서 스스로 Destroy를 부르는데, 그동안 `CCollisionManager`는 아직 Collider 목록을 돌고 있습니다. 그래서 Client는 `Destroy`와 `DontDestroySceneLoad` 하나만 부르고, 나머지는 Engine이 맡게 했습니다.

### Update에서 지울 오브젝트: `Destroy`

```cpp
static void Destroy(CGameObject* pObj) { pObj->Set_Destroy(); }  // 삭제 표시만
```

- 해제는 `CLayer`가 Update를 돌다 삭제 표시를 확인할 때 목록에서 빼고 `Safe_Release`합니다. 충돌 콜백 안에서 불러도 돌고 있는 목록이 바뀌지 않습니다.
- 삭제 표시가 붙은 오브젝트는 해제 전까지 렌더 그룹에 들어가지 않습니다.

### Scene 교체 때 남길 오브젝트: `DontDestroySceneLoad`

```text
DontDestroySceneLoad(obj) → CManagement::Add_CacheObject: 캐시가 참조 하나를 쥠
Set_Scene(new)
  → Safe_Release(이전 Scene): Layer가 오브젝트를 Release해도 캐시 참조가 남아 해제되지 않음
  → Load_CacheObject: LayerMask에 적힌 Layer 이름, 키로 새 Scene Layer에 넣고(AddRef)
                      비워진 충돌 목록에 Rect, Sphere Collider를 다시 Add_Collider
```

`CLogoScene`이 Player를 만든 뒤 `DontDestroySceneLoad`로 캐시에 넣는 것이 사용 예입니다.

### Scene 교체 시점: PendingEvent

Trigger나 버튼도 Scene 안의 오브젝트라, Update 중에 바로 Scene을 바꾸면 돌고 있는 자기 Scene을 지웁니다. 그래서 교체는 `Add_PendingEvent`로 예약하고, `Render_Scene`이 렌더링을 끝낸 뒤 실행합니다. `CFadeManager`는 Fade_In이 화면을 다 덮은 프레임에 교체를 예약하고, 새 Scene에서 Fade_Out으로 다시 밝힙니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| `Engine/Header/CGameObject.h` | `Destroy`, `DontDestroySceneLoad`, `Is_Destroy` |
| `Engine/Code/CLayer.cpp` | 삭제 표시 오브젝트 해제 |
| `Engine/Code/CManagement.cpp` | `Add_CacheObject`, `Set_Scene`, `Load_CacheObject`, `Add_PendingEvent`, `Render_Scene` |
| `Client/Code/CFadeManager.cpp`, `Client/Code/CFadeUI.cpp` | Fade 전환과 Scene 교체 예약 |
| `Client/Code/CLogoScene.cpp` | Player 캐시 등록 |

---

## 04 Collider 참조 해제와 Sphere, Rect 판정

### Collider 참조 해제

Collider는 소유 오브젝트, `CCollisionManager`, 겹쳐 있던 상대 Collider들이 함께 가리켜, 오브젝트가 지워진 뒤 남은 주소를 건드리는 dangling이 생겼습니다. 소유는 오브젝트에만 두고 나머지는 주소만 들게 한 뒤, Collider가 해제될 때 스스로 빠지게 했습니다.

```cpp
void CCollider::Free()
{
	CCollisionManager::GetInstance()->Remove_Collider(this);
	m_usetOverlapCol.clear();
	CComponent::Free();
}

void CCollisionManager::Remove_Collider(CCollider* pColComonent)
{
	Remove_CheckMember(pColComonent);   // 다른 Collider들의 겹침 목록에서 제거
	auto it = std::remove(m_vecCollider.begin(), m_vecCollider.end(), pColComonent);
	m_vecCollider.erase(it, m_vecCollider.end());
}
```

Collider를 끌 때(`On_Disable`)도 `Remove_CheckMember`로 상대 겹침 목록에서 빠집니다.

### Sphere, Rect 판정: `SphereRectCollision`

탄막처럼 Sphere hitbox를 쓰는 투사체가 Player(Rect)를 지나가도 맞지 않는 경우가 있었습니다. 이전 코드는 x축에서 Rect 양 끝 중 구 중심에 가까운 쪽을 고르는 계산을 y, z축에도 똑같이 적용해, 구 중심이 Rect 범위 안에 있는지는 비교하지 않았습니다. 그래서 가장 가까운 점이 언제나 꼭짓점이 되어, 탄이 Player 사각형 안에 있어도 꼭짓점까지 거리가 반지름보다 멀면 맞지 않았습니다.

수정한 코드는 축마다 범위 안인지 먼저 비교합니다.

```cpp
if (vSpherePos.x < vRectMin.x)          vClosestPoint.x = vRectMin.x;
else if (vSpherePos.x > vRectMax.x)     vClosestPoint.x = vRectMax.x;
else                                    vClosestPoint.x = vSpherePos.x;   // 범위 안이면 구 중심 좌표
// y, z도 같은 방식

vClosestPoint = vClosestPoint - vSpherePos;
_float fDistance = D3DXVec3LengthSq(&vClosestPoint);
_float fRadius = pSrc->Get_Radius() * pSrc->Get_Scale();
return fDistance <= (fRadius * fRadius);
```

탄이 사각형 안에 있으면 거리가 0이 되고, 바깥이면 가장 가까운 면이나 모서리까지 거리를 재므로 탄이 Player에 닿는 프레임에 Enter가 들어갑니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| `Engine/Code/CCollider.cpp` | 해제, 비활성화 시 Manager와 상대 겹침 목록에서 제거 |
| `Engine/Code/CCollisionManager.cpp` | `Add_Collider`, `Remove_Collider`, `Remove_CheckMember`, `SphereRectCollision` |
| `Engine/Code/CRectCollider.cpp`, `Engine/Code/CSphereCollider.cpp` | 도형별 판정 분기 |

---

## 작성자 표시

팀 프로젝트라 일부 파일에는 팀원이 고친 줄이 섞여 있습니다. `source-manifest.json`에 파일마다 원본 커밋 기준 `git blame` 줄 수와 다른 작성자를 적었습니다. blame은 각 줄을 마지막으로 고친 사람을 보여 주므로 기여량 자체와는 다릅니다.

## 빠진 것

- 게임 리소스(`Client/Bin`)와 원본 Git 이력
- 팀원이 주로 작성한 Client 코드(Player, 몬스터, UI, 맵 등)와 Engine 파일 일부(지형 텍스처, 카메라 등)
- FMOD, ImGui 같은 외부 라이브러리

그래서 이 저장소만으로는 빌드되지 않습니다.
