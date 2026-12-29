# 03 사막 던전 보스

[← README](../README.md) | [이전: 02 Scene 전환 시 오브젝트 유지](02-scene.md) | [다음: 04 탄막 충돌 판정](04-collision.md)

기술: CBoss3Body 추상 클래스, deque 이동 궤적, WallChecker

머리와 몸체 네 개가 한 줄로 이어져 방 안을 도는 보스입니다. 머리가 몸체 목록을 갖고 따라올 위치와 공격할 몸체를 정하고, 몸체는 CBoss3Body를 상속해 저마다 다른 공격만 구현합니다.

## 궤적 추종과 재정렬

머리가 0.35 움직일 때마다 위치를 deque에 넣고, 몸체 i는 (i + 1) × 11번째 점을 따라갑니다. 머리를 바로 쫓지 않아 모서리에서도 머리가 지나간 길을 그대로 밟습니다.

부서진 몸체는 LateUpdate에서 목록에서 빠지고, 남은 몸체는 매 프레임 지금의 목록 순서로 목표 점을 다시 받습니다. 그래서 뒤에 있던 몸체가 한 칸 앞 점을 목표로 삼아 빈자리를 메우고, 간격의 두 배 넘게 벌어지면 2.5배 속도로 따라붙습니다.

[시연 영상: 머리 궤적 추종](https://www.youtube.com/watch?v=h-GAey4My9A&t=667s)

<details>
<summary>몸체 목록, 머리 궤적 기록, 몸체 추종, 파괴 후 재정렬 코드</summary>

```cpp
// Client/Header/CBoss3Body.h: 네 몸체의 공통 부모, 공격은 몸체마다 구현
virtual void OnLight_Attack() PURE;
virtual void OnAttack() PURE;

// Client/Header/CBossDesert.h: 머리가 갖는 몸체 목록과 이동 궤적
vector<CBoss3Body*>     m_vecNode;
deque<_vec3>            m_deqHeadTrail;

// Client/Code/CBossDesert.cpp
void CBossDesert::Record_HeadTrail()
{
    // ...
    if (D3DXVec3LengthSq(&vDest) >= m_fRecordStep * m_fRecordStep)
        m_deqHeadTrail.push_front(vPos);                    // 0.35만큼 움직일 때마다 기록

    const _int maxPoints = ((_int)m_vecNode.size() + 1) * PointsPerSegment() + 64;
    while ((_int)m_deqHeadTrail.size() > maxPoints)
        m_deqHeadTrail.pop_back();                          // 몸체가 다 지나간 점은 버림
}

void CBossDesert::Apply_TrainBody(const _float fTimeDelta)
{
    const int pps = PointsPerSegment();                     // 몸체 간격 4 / 기록 간격 0.35
    // ...
    for (size_t i = 0; i < m_vecNode.size(); ++i)
    {
        const int idx = (int)((i + 1) * pps);               // 지금의 목록 순서로 목표 점을 정함
        if (idx >= (int)m_deqHeadTrail.size()) continue;   // 궤적이 아직 부족하면 넘어감

        _vec3 vTarget = m_deqHeadTrail[idx];
        // ...
        _float speed = baseSpeed;
        if (fDist > m_fBodySpacing * 2.f)
            speed *= catchMul;                              // 멀리 떨어지면 2.5배로 따라붙음
        // ...
    }
}

void CBossDesert::LateUpdate_GameObject(const _float fTimeDelta)
{
    // ...
    // 죽은 노드 제거: 뒤 몸체들의 목록 순서가 한 칸씩 당겨짐
    for (auto pNode = m_vecNode.begin(); pNode != m_vecNode.end();)
    {
        if ((*pNode)->Get_IsDead())
        {
            pNode = m_vecNode.erase(pNode);
            continue;
        }
        ++pNode;
    }
}
```

</details>

코드: [CBossDesert.cpp](../Client/Code/CBossDesert.cpp), [CBoss3Body.h](../Client/Header/CBoss3Body.h)

## 벽 회전

머리 앞뒤, 좌우의 판정 상자로 벽을 찾아 모서리에서는 90°, 앞만 막히면 90°나 45°로 돕니다. 회전을 여러 프레임에 나눠 적용해 궤적이 곡선으로 남습니다.

## 공격

0부터 남은 몸체 수까지 무작위로 뽑아 0이면 Body Light, 나머지는 뽑힌 번호 몸체의 공격입니다.

- 회전 탄막: 쏘는 방향을 돌려 가며 뿌립니다.
- 원형 탄막: 10° 간격 36발을 세 번 쏩니다.
- 용암 장판: 떨어진 자리에 10초 동안 남습니다.
- 불 몬스터: 떨어진 자리에서 Player가 다가오거나 10초가 지나면 터집니다.
- Body Light: 머리가 멈추고 몸체들이 피해 영역을 켠 채 벽 법선으로 진행 방향을 반사하며 튕기다가, 끝나면 빠른 속도로 줄에 돌아옵니다.

[시연 영상: Body Light](https://www.youtube.com/watch?v=h-GAey4My9A&t=651s), [시연 영상: 용암 장판](https://www.youtube.com/watch?v=h-GAey4My9A&t=687s)

<details>
<summary>벽 회전, 공격 선택, Body Light 반사 코드</summary>

```cpp
// Client/Code/CBossDesert.cpp
void CBossDesert::CheckWall(const _float fTimeDelta)
{
    // ...
    if ((m_pUpChecker->Is_Wall() && m_pLeftChecker->Is_Wall()) ||
        (m_pDownChecker->Is_Wall() && m_pRightChecker->Is_Wall()))
    {
        m_eState = TURN;
        m_pMovement->Turn(D3DXToRadian(90.f));              // 모서리: 90° 회전
        return;
    }
    // ... 반대쪽 모서리는 -90°

    // 나아가는 쪽 하나만 벽이면 90°와 45° 중 무작위
    _int i = Get_Int_Random<_int>(0, 1);
    if (IsLeftWall || IsRightWall || IsUpWall || IsDownWall)
    {
        if (i) m_pMovement->Turn(D3DXToRadian(90.f));
        else m_pMovement->Turn(D3DXToRadian(45.f));
        m_eState = TURN;
    }
}

void CBossDesert::Attack(const _float fTimeDelta)
{
    // ... 쿨타임, 모든 몸체 준비 확인
    size_t i = m_vecNode.size() + n_fAttackCnt - 1;         // n_fAttackCnt = 1
    _int iPattern = Get_Int_Random<_int>(0, (_int)i);

    if (iPattern == 0)
    {
        m_eState = LIGHT;                                   // Body Light
        for (auto pNode : m_vecNode)
            pNode->OnLight_Attack();
        m_pMovement->Set_IsMove(false);                     // 머리는 멈춤
    }
    else
        m_vecNode[iPattern - 1]->OnAttack();               // 몸체별 투사체
}

// Client/Code/CBoss3CircleBody.cpp: Body Light 중 벽에 닿으면 반사
if (m_pWallChecker->Is_Wall() && m_pWallChecker->Get_ColState() == ENTER_COL)
{
    _vec3 vNormal = m_pWallChecker->Get_ColNormal();
    _float fScalar = D3DXVec3Dot(&m_vDir, &vNormal);
    m_vDir = m_vDir - (2.f * fScalar) * vNormal;
    D3DXVec3Normalize(&m_vDir, &m_vDir);
}
```

</details>

코드: [CBossDesert.cpp](../Client/Code/CBossDesert.cpp), [CBoss3CircleBody.cpp](../Client/Code/CBoss3CircleBody.cpp)

## 체력

HP Bar는 머리와 몸체 체력을 합쳐 보여 주고, 몸체가 남아 있는 동안 머리는 무적입니다.

코드: [CBossDesertHPBar.cpp](../Client/Code/CBossDesertHPBar.cpp)
