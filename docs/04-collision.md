# 04 탄막 충돌 판정

[← README](../README.md) | [이전: 03 사막 던전 보스](03-desert-boss.md)

기술: Sphere, AABB 충돌 판정, 최근접점, Remove_Collider

## Sphere, AABB 최근접점 계산

탄막 피격 판정이 이상하다고 팀원이 알려줘 확인해 보니, 탄이 Player에 닿았는데 맞지 않거나 닿지 않았는데 HP가 깎이는 경우가 있었습니다.

게임을 멈추고 Collider 디버그 선을 켠 뒤 카메라를 돌려 보니, 두 Collider의 실제 위치와 접촉을 나타내는 빨간 선이 서로 맞지 않았습니다. 판정 코드를 보니 제가 AABB 충돌 식을 잘못 작성해, 구 중심과 가장 가까운 점이 언제나 AABB의 꼭짓점으로 정해지고 있었습니다. 그래서 축마다 구 중심이 AABB 범위 안에 있는지 먼저 비교하게 식을 고쳤습니다.

Player의 Rect Collider는 AABB라서, 구 중심과 가장 가까운 점의 좌표를 x, y, z축마다 따로 구합니다. 구 중심에서 가장 가까운 점까지 거리가 반지름 이하이면 닿은 것으로 판정합니다. 이전 식은 x축에서 양 끝 중 구 중심에 가까운 쪽을 고르는 계산을 y, z축에도 똑같이 적용해, 구 중심이 AABB 범위 안에 있는 축에서도 끝값을 썼습니다. 고친 식은 범위 밖이면 가까운 끝값을, 범위 안이면 구 중심 좌표를 그대로 씁니다.

탄이 Player에 닿는 프레임에 바로 맞고, 닿지 않은 탄에는 맞지 않습니다.

<details>
<summary>수정 전후 판정 코드</summary>

```cpp
// Engine/Code/CCollisionManager.cpp: SphereRectCollision
// 수정 전: 범위 안인지 비교 없이 양 끝 중 가까운 쪽만 고르는 x축 계산을 y, z에도 적용 → 최근접점이 늘 꼭짓점
if (fabsf(vSpherePos.x - vRectMin.x) > fabsf(vSpherePos.x - vRectMax.x))
    vClosestPoint.x = vRectMax.x;
else
    vClosestPoint.x = vRectMin.x;
// ... y, z도 같은 방식

// 수정 후: 범위 밖일 때만 끝값으로 자르고, 범위 안이면 구 중심 좌표를 그대로 사용
if (vSpherePos.x < vRectMin.x)          vClosestPoint.x = vRectMin.x;
else if (vSpherePos.x > vRectMax.x)     vClosestPoint.x = vRectMax.x;
else                                    vClosestPoint.x = vSpherePos.x;
// ... y, z도 같은 방식

vClosestPoint = vClosestPoint - vSpherePos;
_float fDistance = D3DXVec3LengthSq(&vClosestPoint);
_float fRadius = pSrc->Get_Radius() * pSrc->Get_Scale();
return fDistance <= (fRadius * fRadius);    // 최근접점까지 거리와 반지름 비교
```

</details>

코드: [CCollisionManager.cpp](../Engine/Code/CCollisionManager.cpp)

## Collider 참조 해제

몬스터를 잡아도 Collider 디버그 선이 남는 것을 보고 참조 카운트가 원인이라고 판단했습니다.

Collider는 소유 오브젝트와 CCollisionManager, 겹쳐 있던 상대 Collider들이 함께 가리켜서, 오브젝트가 지워진 뒤 남은 주소를 건드리는 dangling이 생겼습니다. 소유는 오브젝트에만 두고 나머지는 주소만 들게 한 뒤, Collider가 해제될 때 Remove_Collider로 CCollisionManager 목록과 상대 Collider들의 겹침 목록에서 빠지게 했습니다.

<details>
<summary>Collider 해제, 참조 정리 코드</summary>

```cpp
// Engine/Code/CCollider.cpp
void CCollider::Free()
{
    CCollisionManager::GetInstance()->Remove_Collider(this);
    m_usetOverlapCol.clear();
    CComponent::Free();
}

void CCollider::On_Disable()
{
    // ... 상태 초기화
    m_usetOverlapCol.clear();
    CCollisionManager::GetInstance()->Remove_CheckMember(this);
}

// Engine/Code/CCollisionManager.cpp
void CCollisionManager::Remove_Collider(CCollider* pColComonent)
{
    if (!pColComonent) return;

    Remove_CheckMember(pColComonent);

    auto it = std::remove(m_vecCollider.begin(), m_vecCollider.end(), pColComonent);
    m_vecCollider.erase(it, m_vecCollider.end());
}

void CCollisionManager::Remove_CheckMember(CCollider* pColComonent)
{
    for (auto* p : m_vecCollider)
    {
        if (p && p != pColComonent)
            p->Release_OverlapMember(pColComonent);
    }
}
```

</details>

코드: [CCollider.cpp](../Engine/Code/CCollider.cpp), [CCollisionManager.cpp](../Engine/Code/CCollisionManager.cpp)
