# Moonlighter-Portfolio

Moonlighter를 DirectX 9 자체 엔진으로 옮긴 학습용 모작입니다. 저는 팀장을 맡아 팀원 역량에 맞게 작업을 나누고, Engine DLL의 프레임워크로 GameObject, Component, Layer 구조와 충돌, Scene 전환을 만들었습니다. 팀원들은 프레임워크 위에서 Player, 몬스터, UI, 맵을 만들었고, 후반에는 저도 사막 던전 보스를 만들었습니다.

- 포트폴리오 페이지: https://soexdobin.xyz/projects/moonlighter/?ref=github
- 시연 영상: https://www.youtube.com/watch?v=h-GAey4My9A

## 개요

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025.11 ~ 2025.12 |
| 제작 | 5인 팀, 학습 목적 모작 |
| 개발 환경 | C++, DirectX 9, D3DX9 |
| 라이브러리 | DirectInput 8, FMOD, ImGui |
| 담당 | 팀장, Engine 프레임워크, Client 사막 던전 보스 |

## 전체 흐름

한 프레임은 CMainApp이 입력, Scene Update, 충돌 검사, LateUpdate, Render 순서로 돌리고, 렌더링이 끝나면 예약해 둔 Scene 교체를 실행합니다.

- 프레임: 입력 → Scene Update, 삭제 처리 → 충돌 검사, On_Collision → LateUpdate → Render, PendingEvent
- Scene 교체: DontDestroySceneLoad로 캐시가 참조 보유 → 이전 Layer가 참조를 놓음 → 캐시 참조가 남은 오브젝트만 생존 → 새 Layer, 충돌 목록 등록

## 담당 구현과 결과

### 01 GameObject, Component, Layer 프레임워크

GameObject에 Component를 붙여 오브젝트를 만들고, 커스텀 Component와 Layer 이름은 Client가 등록하며, LayerMask 비트로 충돌 대상을 먼저 거릅니다.

- 결과: 클라이언트 개발자는 전투 수치나 이동 같은 기능을 Engine 수정 없이 Client Component로 직접 작성해 적용할 수 있었습니다.
- 기술 설명: [GameObject와 Component, Layer, LayerMask 충돌 필터, 프레임 실행 순서](docs/01-framework.md)

### 02 Scene 전환 시 오브젝트 유지

DontDestroySceneLoad를 부른 오브젝트를 캐시에 보관해, Scene이 바뀌어도 캐릭터와 데이터, UI를 이어서 사용합니다.

- 결과: Player의 스테이터스와 인벤토리는 물론 팀원이 만든 HP Bar, 무기, 코인 UI까지 Scene마다 새로 만들지 않고 계속 사용할 수 있었습니다.
- 기술 설명: [Update에서 지울 오브젝트, Scene 교체 때 남길 오브젝트, Scene 교체 시점](docs/02-scene.md)

### 03 사막 던전 보스

머리가 몸체 목록으로 따라올 위치와 공격을 정해, 몸체가 어떤 순서로 부서져도 남은 몸체가 한 줄로 움직이며 공격합니다.

- 결과: 부서진 몸체를 목록에서 빼기만 하면 뒤 몸체가 빈자리를 메우고, 부서진 몸체의 공격도 더는 나오지 않습니다.
- 기술 설명: [몸체 구조, 궤적 추종과 재정렬, 벽 회전, 공격, 체력](docs/03-desert-boss.md)

## 트러블슈팅

### 04 탄막 충돌 판정

팀원이 알려 준 탄막 피격 판정 오류의 원인을 잘못 작성한 AABB 충돌 식에서 찾아 고쳤습니다.

- 결과: 탄이 Player에 닿는 프레임에 바로 맞고, 닿지 않은 탄에는 맞지 않습니다.
- 기술 설명: [Sphere, AABB 최근접점 계산](docs/04-collision.md)

### 05 Collider 참조 해제

몬스터를 잡아도 Collider 디버그 선이 남는 것을 보고, 참조 카운트에서 원인을 찾아 고쳤습니다.

- 결과: Collider가 해제될 때 CCollisionManager 목록과 상대 Collider들의 겹침 목록에서 빠집니다.
- 기술 설명: [Collider 해제, 참조 정리](docs/05-collider-release.md)

## 저장소 안내

- 게임 리소스와 외부 라이브러리, 팀원이 주로 작성한 코드를 뺐기 때문에 저장소만으로는 빌드되지 않습니다.
- 팀원이 고친 줄이 섞인 파일은 [source-manifest.json](source-manifest.json)에 작성자를 적었습니다.
