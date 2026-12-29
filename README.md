# Moonlighter 모작: 담당 코드 기술 문서

2D 게임 《Moonlighter》를 DirectX 9 자체 엔진과 2.5D 화면으로 옮긴 5인 팀 학습용 모작입니다. 저는 팀장으로 Engine 프레임워크와 사막 던전 보스를 만들었고, 이 저장소에는 제가 맡은 코드만 모았습니다.

- **[포트폴리오 페이지](https://soexdobin.xyz/projects/moonlighter/?ref=github)**: 플레이 영상과 함께 보는 요약
- **[시연 영상 (YouTube)](https://www.youtube.com/watch?v=h-GAey4My9A)**

코드를 읽기 위한 저장소입니다. 게임 리소스, 외부 라이브러리, 팀원이 작성한 코드가 빠져 있어 이 저장소만으로는 빌드, 실행되지 않습니다.

## 개요

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025.11 ~ 2025.12 |
| 제작 | 5인 팀, 학습 목적 모작 |
| 개발 환경 | C++, DirectX 9, D3DX9 |
| 라이브러리 | DirectInput 8, FMOD, ImGui |
| 담당 | 팀장, Engine 프레임워크, Client 사막 던전 보스 |
| 개발 도구 | Visual Studio, Git / GitHub |

## 목차

장 번호와 제목은 포트폴리오 페이지와 같습니다. 페이지에서 요약을 읽고, 구조와 함수가 궁금하면 같은 번호의 장을 읽으면 됩니다.

| 장 | 내용 | 시작할 코드 |
| --- | --- | --- |
| [01 GameObject, Component, Layer 프레임워크](#01-gameobject-component-layer-프레임워크) | Component 추가, Layer 이름 등록, LayerMask 충돌 필터, 오브젝트 삭제 | [CGameObject.h](Engine/Header/CGameObject.h) |
| [02 Scene 전환 시 오브젝트 유지](#02-scene-전환-시-오브젝트-유지) | 오브젝트 캐시, 새 Scene 재등록, Scene 교체 시점 | [CManagement.cpp](Engine/Code/CManagement.cpp) |
| [03 사막 던전 보스](#03-사막-던전-보스) | 머리의 몸체 관리, 궤적 추종, 공격 선택 | [CBossDesert.cpp](Client/Code/CBossDesert.cpp) |
| [04 탄막 충돌 판정](#04-탄막-충돌-판정) (TROUBLESHOOTING) | 잘못 작성한 Sphere, AABB 충돌 식 수정 | [CCollisionManager.cpp](Engine/Code/CCollisionManager.cpp) |

## 전체 구조

| 폴더 | 내용 |
| --- | --- |
| [`Base`](Base) | 참조 카운트를 관리하는 최상위 클래스 `CBase` |
| [`Engine`](Engine) | GameObject, Component, Layer, Scene, 충돌, 렌더 그룹, 입력, 사운드를 담은 DLL |
| [`Client`](Client) | Engine을 사용하는 게임 코드. 사막 던전 보스, Fade, Trigger, 커스텀 Component 작성 예제 |

한 프레임은 [`CMainApp`](Client/Code/CMainApp.cpp)에서 아래 순서로 실행됩니다. 충돌 검사는 모든 오브젝트가 Update에서 움직인 뒤에 한 번 돌고, Scene 교체는 렌더링까지 끝난 뒤에 실행됩니다.

```text
Update
  CDInputManager::Update_InputDev       입력
  CManagement::Update_Scene             Scene → Layer(번호 순) → GameObject → Component
  CCollisionManager::Update_Collision   충돌 검사, On_Collision 호출
LateUpdate
  CManagement::LateUpdate_Scene
  CFadeManager::Check_FadeEnd_Event     Fade가 끝났으면 Scene 교체를 PendingEvent로 예약
Render
  CManagement::Render_Scene             Priority → NonAlpha → Alpha(먼 것부터) → UI
                                        → 예약된 PendingEvent 실행
```

---

## 01 GameObject, Component, Layer 프레임워크

팀원 모두가 Engine 하나를 같이 쓰면서 Player, 몬스터, UI, 맵을 나눠 만들었기 때문에, 게임 기능을 붙일 때마다 Engine을 고치지 않아도 되게 해야 했습니다. 그래서 Unity의 GameObject, Component 구조에 착안해 Engine에는 Component 틀과 Layer 번호, 생명주기만 두고, 게임에 필요한 이름과 기능은 Client가 등록하게 했습니다.

### GameObject와 Component

`Add_Component`는 태그 종류에 따라 두 가지입니다. Engine이 제공하는 Component는 `PROTOTYPE_COMPONENT` enum으로, 클라이언트 개발자가 작성한 커스텀 Component는 문자열 태그로 찾습니다.

```cpp
// Client/Code/CBossDesert.cpp
// Engine Component
m_pColCom = Add_Component<CRectCollider>(ID_DYNAMIC, L"Collider_Com", RECT_COLLIDER);

// 커스텀 Component
m_pCombatStats = Add_Component<CCombatStats>(ID_DYNAMIC,
    n_wsCombatStat, CDataManager::Get_ClientPrototypeTag(COMBAT_STATS));
```

두 함수 모두 `CPrototypeManager`에 등록된 Prototype을 복제하고, 소유 오브젝트를 지정한 뒤 오브젝트의 Component 목록에 넣습니다. 커스텀 Component는 `Ready_Prototype`에 문자열 태그와 함께 한 번 등록하면 Engine Component와 같은 방식으로 붙일 수 있습니다.

- **갱신**: `Update_GameObject`는 오브젝트에 붙은 모든 Component를 갱신하고, `LateUpdate_GameObject`는 `ID_DYNAMIC`으로 추가한 Component만 갱신합니다.
- **충돌 등록**: Rect, Sphere Collider는 복제될 때 `CCollisionManager`의 검사 목록에 자동으로 들어갑니다. Client에서 따로 등록하는 코드는 없습니다.
- **작성 예제**: 팀원이 따라 쓸 수 있게 커스텀 Component, GameObject, Manager 예제를 하나씩 두었습니다([CTmpCustomComponent](Client/Code/CTmpCustomComponent.cpp), [CExampleObject](Client/Code/CExampleObject.cpp), [CExampleManager](Client/Code/CExampleManager.cpp)).

### Layer 이름 등록

Engine에는 `LAYER0`~`LAYER15` 번호만 있습니다. Scene은 준비 단계에서 Layer 16개를 모두 만들고, Client는 번호 순서대로 Player, Monster, UI 같은 이름을 `CLayerHelper`에 등록합니다. 이후 Client 코드는 이름으로 Layer를 찾고, 이름을 번호로 바꾸는 일은 `CLayerHelper`가 합니다.

`CLayer::Add_GameObject`로 오브젝트를 넣으면 Layer 비트, Layer 이름, 오브젝트 키가 오브젝트의 `LayerMask`에 기록됩니다. Layer 비트는 충돌 필터에, Layer 이름과 키는 02의 Scene 전환에 쓰입니다.

### LayerMask 충돌 필터

```cpp
// Engine/Header/TagLayerMask.h
LAYERID  eLayerID;   // 오브젝트가 속한 Layer 비트
_uint16  iMask;      // 충돌을 검사할 Layer 비트, 기본값은 16개 모두

// Client/Code/CWallChecker.cpp: 보스의 벽 감지 상자는 환경 오브젝트만 검사
Get_LayerMask().Ease_Mask();    // 모두 끔
Get_LayerMask().Add_Mask(CDataManager::GetInstance()->Get_LayerTag(ENVIRONMENT_LAYER));
```

`CCollisionManager::Update_Collision`은 Collider 한 쌍마다 다음 순서로 검사합니다.

1. 삭제 예정이거나 꺼져 있는 Collider는 건너뜁니다.
2. `(src.iMask & dst.eLayerID) != 0`일 때만 Rect, Sphere 도형 판정을 합니다. Mask에서 걸러진 쌍은 거리를 계산하지 않습니다.
3. 지난 프레임에 겹쳐 있던 목록과 비교해 Enter, Stay, Exit를 정합니다.
4. dst의 `iMask`로 반대 방향도 따로 검사합니다. 그래서 벽 감지 상자처럼 한쪽만 반응하는 관계도 만들 수 있습니다.
5. 결과를 각 오브젝트의 `On_Collision`에 전달합니다. 피해를 받을지, 밀려날지는 오브젝트가 정합니다.

### 오브젝트 삭제

투사체는 `On_Collision` 안에서 스스로를 지우기도 합니다. 충돌 목록을 도는 중에 오브젝트가 바로 해제되지 않도록, `Destroy`는 삭제 표시만 합니다. 다음 Update에서 `CLayer::Update_Layer`가 삭제 표시를 확인해 목록에서 빼고 해제합니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| [CGameObject.h](Engine/Header/CGameObject.h), [CGameObject.cpp](Engine/Code/CGameObject.cpp) | `Add_Component`, Component 갱신, `Destroy`, `Init_Layer` |
| [CPrototypeManager.cpp](Engine/Code/CPrototypeManager.cpp) | Engine, 커스텀 Component의 Prototype 등록과 복제 |
| [CScene.cpp](Engine/Code/CScene.cpp), [CLayer.cpp](Engine/Code/CLayer.cpp) | Layer 생성, 오브젝트 추가와 갱신, 삭제 |
| [CLayerHelper.cpp](Engine/Code/CLayerHelper.cpp) | Layer 이름 등록, 이름과 번호 변환 |
| [TagLayerMask.h](Engine/Header/TagLayerMask.h), [TagLayerMask.cpp](Engine/Code/TagLayerMask.cpp) | `Add_Mask`, `Sub_Mask`, `Ease_Mask` |
| [CCollisionManager.cpp](Engine/Code/CCollisionManager.cpp) | `Update_Collision` |
| [CRenderer.cpp](Engine/Code/CRenderer.cpp) | 렌더 그룹 순서, Alpha 거리 정렬, UI 우선순위 정렬 |

---

## 02 Scene 전환 시 오브젝트 유지

Player의 스테이터스와 인벤토리를 유지한 채 던전을 진행하는 게임인데, Scene을 바꾸면 이전 Scene의 오브젝트가 모두 해제됩니다. Scene이 바뀌어도 쓰던 캐릭터와 데이터, UI를 그대로 이어서 써야 했습니다. 그래서 남길 오브젝트에 `DontDestroySceneLoad`만 부르면, Engine이 캐시에 보관했다가 새 Scene에 다시 등록하게 했습니다.

### 사용 방법

들어갈 Layer 이름과 오브젝트 키를 `Init_Layer`로 적고 `DontDestroySceneLoad`를 부릅니다.

```cpp
// Client/Code/CLogoScene.cpp
if (CGameObject* pPlayer = CPlayer::Create(pGraphicDev))
{
    pPlayer->Init_Layer(CDataManager::GetInstance()->Get_LayerTag(PLAYER_LAYER), L"Player");
    Engine::CGameObject::DontDestroySceneLoad(pPlayer);
}
```

### 오브젝트 캐시와 재등록

```cpp
// Engine/Code/CManagement.cpp
HRESULT CManagement::Set_Scene(CScene* pScene)
{
    if (pScene == nullptr) return E_FAIL;
    Safe_Release(m_pCurScene);   // 이전 Scene의 Layer가 오브젝트 참조를 놓음
    m_pCurScene = pScene;
    Load_CacheObject();          // 캐시에 남은 오브젝트를 새 Scene에 등록
    return S_OK;
}
```

1. 캐시에 넣은 오브젝트는 캐시가 참조 하나를 쥐고 있어, 이전 Scene이 해제되어도 참조 카운트가 0이 되지 않습니다.
2. `Load_CacheObject`는 `LayerMask`에 기록된 Layer 이름과 키로 새 Scene의 Layer를 찾아 오브젝트를 넣고, 새 Layer 몫으로 참조를 하나 늘립니다.
3. 충돌 검사 목록은 새 Scene을 준비할 때 비워지므로, 오브젝트의 Rect, Sphere Collider를 다시 등록합니다.

값을 새 오브젝트로 복사하지 않고 쓰던 오브젝트를 그대로 넘기는 방식입니다. 그 결과 Player의 스테이터스와 인벤토리는 물론 팀원이 만든 HP Bar, 무기, 코인 UI까지 Scene마다 새로 만들지 않고 계속 사용할 수 있었습니다.

### Scene 교체 시점

Scene 교체를 요청하는 Trigger와 버튼도 현재 Scene에 속한 오브젝트입니다. Update 도중에 Scene을 바꾸면 실행 중인 오브젝트까지 해제되므로, 교체는 `Add_PendingEvent`로 예약하고 렌더링이 끝난 뒤 실행합니다.

```text
CFadeManager::Fade_In(교체 함수)      화면이 어두워지기 시작
  → Check_FadeEnd_Event              화면이 모두 덮인 프레임에 교체 함수를 PendingEvent로 예약
  → CManagement::Render_Scene        렌더링을 마치고 교체 함수 실행 → Set_Scene
CFadeManager::Fade_Out()             새 Scene에서 화면을 밝힘
```

Fade 화면으로 쓰는 `CFadeUI`도 `DontDestroySceneLoad`로 캐시에 넣어, Scene이 바뀌는 동안 화면을 계속 덮습니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| [CManagement.cpp](Engine/Code/CManagement.cpp) | `Add_CacheObject`, `Set_Scene`, `Load_CacheObject`, `Add_PendingEvent`, `Render_Scene` |
| [CGameObject.cpp](Engine/Code/CGameObject.cpp) | `DontDestroySceneLoad`, `Init_Layer` |
| [CFadeManager.cpp](Client/Code/CFadeManager.cpp), [CFadeUI.cpp](Client/Code/CFadeUI.cpp) | Fade 진행, 끝난 뒤 실행할 함수 예약 |
| [CTrigger.cpp](Client/Code/CTrigger.cpp) | 지정한 오브젝트가 닿으면 등록된 함수 실행 |
| [CLogoScene.cpp](Client/Code/CLogoScene.cpp) | Player를 캐시에 넣는 사용 예 |

---

## 03 사막 던전 보스

머리와 몸체 네 개가 한 줄로 이어진 보스입니다. 몸체가 어떤 순서로 부서지든 남은 몸체가 줄을 이어 움직이고 공격하게 해야 했습니다. 그래서 머리가 몸체 목록을 갖고 따라올 위치와 공격할 몸체를 정하고, 몸체는 저마다 다른 공격만 구현하게 나눴습니다.

```text
CBossDesert (머리)
  ├─ CBoss3HeadMovement         머리의 이동과 회전 Component
  ├─ CWallChecker               상하좌우 벽 감지
  ├─ deque<_vec3>               머리가 지나간 위치
  ├─ vector<CBoss3Body*>        남은 몸체 목록
  │    └─ CBoss3Body            몸체 네 종류의 공통 추상 클래스
  └─ CBossDesertHPBar           머리와 몸체의 체력을 합산한 HP Bar
```

### 머리와 몸체의 역할

머리는 몸체의 종류를 구분하지 않고 `CBoss3Body`의 함수만 부릅니다. 몸체 네 종류는 이 함수들을 각자의 공격으로 구현합니다.

```cpp
// Client/Header/CBoss3Body.h
virtual void OnLight_Attack() PURE;    // 몸체 전체 공격 시작
virtual void OffLight_Attack() PURE;   // 몸체 전체 공격 종료
virtual void OnAttack() PURE;          // 몸체별 공격
```

부서진 몸체는 `LateUpdate_GameObject`에서 목록에서 빠집니다. 따라올 위치와 공격할 몸체를 모두 이 목록으로 정하기 때문에, 부서진 몸체를 빼면 줄 간격과 공격 후보가 함께 바뀝니다. 목록이 비면 머리의 무적이 풀립니다.

### 궤적 추종

1. `Record_HeadTrail`은 머리가 0.35만큼 움직일 때마다 위치를 `deque` 앞에 넣습니다.
2. 몸체 간격 4를 기록 간격 0.35로 나누면 몸체 하나에 점 11개가 돌아갑니다. `Apply_TrainBody`는 목록의 i번째 몸체를 (i + 1) × 11번째 점으로 이동시킵니다.
3. 몸체가 부서지면 뒤에 있던 몸체의 순서가 하나씩 당겨져, 11개 앞의 점을 따라가며 빈자리를 메웁니다.
4. 목표 지점까지 거리가 몸체 간격의 두 배를 넘으면 2.5배 속도로 따라붙습니다.

몸체가 머리의 현재 위치를 바로 쫓으면 꺾이는 곳에서 안쪽으로 질러가게 됩니다. 머리가 지나간 점을 따라가면 모서리에서도 같은 길로 돕니다.

### 벽 회전

`CheckWall`은 상하좌우 `CWallChecker`의 충돌 결과로 회전 각도를 정합니다. 두 면이 막힌 모서리에서는 열린 쪽으로 90° 돌고, 진행 방향의 한 면만 막히면 90°와 45° 중 하나를 무작위로 고릅니다. 회전은 `CBoss3HeadMovement`가 여러 프레임에 나눠 적용하므로, 머리의 궤적과 뒤따르는 몸체의 줄이 곡선으로 이어집니다.

### 공격 선택

`Attack`은 쿨타임 8초가 지나고 모든 몸체가 공격을 마쳤을 때, 0부터 남은 몸체 수 사이의 값을 무작위로 고릅니다. 0이면 몸체 전체 공격, 1 이상이면 해당 순서의 몸체 하나가 공격합니다.

| 공격 | 동작 | 코드 |
| --- | --- | --- |
| 몸체 전체 공격 | 머리가 10초 동안 멈추고, 흩어진 몸체가 벽에 닿으면 `CWallChecker`가 구한 법선으로 방향을 반사 | [CBoss3CircleBody.cpp](Client/Code/CBoss3CircleBody.cpp), [CWallChecker.cpp](Client/Code/CWallChecker.cpp) |
| 회전 탄막 | 세 방향으로 연속 발사하면서 발사 방향을 조금씩 회전 | [CBoss3CircleBody.cpp](Client/Code/CBoss3CircleBody.cpp) |
| 원형 탄막 | 10° 간격으로 한 바퀴를 채운 탄막을 세 번 발사 | [CBoss3DiamondBody.cpp](Client/Code/CBoss3DiamondBody.cpp) |
| 용암 장판 | Player 근처로 포물선 투사체를 던지고, 떨어진 자리에 용암 장판을 생성 | [CBoss3TriangleBody.cpp](Client/Code/CBoss3TriangleBody.cpp), [CBossDesertLavaField.cpp](Client/Code/CBossDesertLavaField.cpp) |
| 불 몬스터 | 투사체가 멈춘 자리에 불 몬스터를 생성하고, Player가 가까이 오거나 시간이 지나면 폭발 | [CBoss3SquareBody.cpp](Client/Code/CBoss3SquareBody.cpp), [CFireMob.cpp](Client/Code/CFireMob.cpp) |

투사체는 몸체의 스프라이트 동작에 맞춰 발사됩니다. 용암 장판과 불 몬스터 공격은 공격 스프라이트의 정해진 프레임에서 투사체를 만듭니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| [CBossDesert.cpp](Client/Code/CBossDesert.cpp) | 몸체 목록, 궤적 추종, 벽 회전, 공격 선택 |
| [CBoss3Body.h](Client/Header/CBoss3Body.h), [CBoss3Body.cpp](Client/Code/CBoss3Body.cpp) | 몸체 공통 추상 클래스, 벽 감지 상자와 피해 영역 생성 |
| [CBoss3HeadMovement.cpp](Client/Code/CBoss3HeadMovement.cpp) | 머리의 이동과 회전 |
| [CBossDesertProjectile.cpp](Client/Code/CBossDesertProjectile.cpp), [CBossDesertProjectile2.cpp](Client/Code/CBossDesertProjectile2.cpp), [CBossDesertProjectile3.cpp](Client/Code/CBossDesertProjectile3.cpp) | 탄막, 용암 장판, 불 몬스터 투사체 |
| [CBossDesertHPBar.cpp](Client/Code/CBossDesertHPBar.cpp) | 머리와 몸체의 체력 합산 |
| [CBoss3IntroCover.cpp](Client/Code/CBoss3IntroCover.cpp) | 보스 등장 연출 |

---

## 04 탄막 충돌 판정

- **상황**: 탄막 피격 판정이 이상하다고 팀원이 알려줘 확인해 보니, 탄이 Player에 닿았는데 맞지 않거나 닿지 않았는데 HP가 깎이는 경우가 있었습니다.
- **목표**: 탄이 Player에 실제로 닿았을 때만 맞은 것으로 판정해야 했습니다.
- **해결**: 게임을 멈추고 Collider 디버그 선을 켠 뒤 카메라를 돌려 보니, 두 Collider의 실제 위치와 접촉을 나타내는 빨간 선이 서로 맞지 않았습니다. 판정 코드를 보니 제가 AABB 충돌 식을 잘못 작성해, 구 중심과 가장 가까운 점이 언제나 AABB의 꼭짓점으로 정해지고 있었습니다. 그래서 축마다 구 중심이 AABB 범위 안에 있는지 먼저 비교하게 식을 고쳤습니다.
- **결과**: 탄이 Player에 닿는 프레임에 바로 맞고, 닿지 않은 탄에는 맞지 않습니다.

### Sphere, AABB 최근접점 계산

탄은 Sphere Collider, Player는 축에 정렬된 Rect Collider(AABB)를 씁니다. `SphereRectCollision`은 AABB에서 구 중심과 가장 가까운 점을 x, y, z축마다 구하고, 구 중심에서 최근접점까지 거리가 반지름 이하이면 닿은 것으로 판정합니다.

수정 전에는 축마다 AABB의 양 끝 중 구 중심에 가까운 쪽을 골랐습니다. 세 축 모두 끝값이 되므로 최근접점은 꼭짓점 여덟 개 중 하나였습니다. 탄이 Player의 옆면 가운데에 닿아도 꼭짓점까지 거리를 쟀습니다.

```cpp
// 수정 전
if (fabsf(vSpherePos.x - vRectMin.x) > fabsf(vSpherePos.x - vRectMax.x))
    vClosestPoint.x = vRectMax.x;
else
    vClosestPoint.x = vRectMin.x;
// y, z도 같은 방식
```

수정한 식은 구 중심이 AABB 범위 밖에 있는 축에서만 끝값을 쓰고, 범위 안에 있는 축에서는 구 중심 좌표를 그대로 씁니다. 옆면에 닿은 탄은 옆면까지, 모서리에 닿은 탄은 모서리까지 거리를 잽니다.

```cpp
// 수정 후: Engine/Code/CCollisionManager.cpp
if (vSpherePos.x < vRectMin.x)          vClosestPoint.x = vRectMin.x;
else if (vSpherePos.x > vRectMax.x)     vClosestPoint.x = vRectMax.x;
else                                    vClosestPoint.x = vSpherePos.x;
// y, z도 같은 방식

vClosestPoint = vClosestPoint - vSpherePos;
_float fDistance = D3DXVec3LengthSq(&vClosestPoint);
_float fRadius = pSrc->Get_Radius() * pSrc->Get_Scale();
return fDistance <= (fRadius * fRadius);
```

거리와 반지름은 제곱한 값끼리 비교해 제곱근 계산을 생략합니다.

### 관련 파일

| 파일 | 내용 |
| --- | --- |
| [CCollisionManager.cpp](Engine/Code/CCollisionManager.cpp) | `SphereRectCollision` |
| [CSphereCollider.cpp](Engine/Code/CSphereCollider.cpp), [CRectCollider.cpp](Engine/Code/CRectCollider.cpp) | 상대 Collider 종류에 따른 판정 함수 호출, 디버그 선 표시 |

---

## 작성자 표시

팀 프로젝트라 일부 파일에는 팀원이 고친 줄이 섞여 있습니다. [`source-manifest.json`](source-manifest.json)에 파일별 `git blame` 줄 수와 다른 작성자를 적었습니다. `git blame`은 각 줄을 마지막으로 고친 사람을 보여 주므로 전체 기여량과는 다릅니다.

## 저장소에 없는 것

- 게임 리소스와 원본 Git 이력(원본은 팀 비공개 저장소)
- 팀원이 주로 작성한 Player, 일반 몬스터, UI, 맵 코드와 일부 Engine 파일
- FMOD, ImGui 등 외부 라이브러리
