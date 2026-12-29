# 04 탄막 충돌 판정

[← README](../README.md) | [이전: 03 사막 던전 보스](03-desert-boss.md)

기술: CCollisionManager, Remove_Collider, 겹침 목록, SphereRectCollision

## Collider 참조 해제

Collider는 소유 오브젝트와 CCollisionManager, 겹쳐 있던 상대 Collider들이 함께 가리켜서, 오브젝트가 지워진 뒤 남은 주소를 건드리는 dangling이 생겼습니다. 소유는 오브젝트에만 두고 나머지는 주소만 들게 한 뒤, Collider가 해제될 때 Remove_Collider로 Manager 목록과 상대들의 겹침 목록에서 스스로 빠지게 했습니다.

Destroy 표시, 렌더 목록에서 제외 → Layer가 Update에서 해제 → Collider Free → Manager, 겹침 목록에서 제거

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

## Sphere, Rect 판정

탄막처럼 Sphere hitbox를 쓰는 투사체는 Player와 Sphere, Rect 판정으로 만나는데, 탄이 Player를 지나가도 맞지 않는 경우가 생겼습니다.

판정은 Rect 위에서 구 중심과 가장 가까운 점을 x, y, z축마다 하나씩 정하고, 구 중심에서 가장 가까운 점까지 거리가 반지름 이하인지 봅니다. 이전 코드는 x축에서 Rect 양 끝 중 구 중심에 가까운 쪽을 고르는 계산을 y, z축에도 똑같이 적용했습니다. 축마다 구 중심이 Rect 범위 안에 있는지는 비교하지 않았기 때문에, 가장 가까운 점은 언제나 Rect의 꼭짓점으로 정해졌습니다. 그래서 탄이 Player 사각형 안에 들어와 있어도 꼭짓점까지 거리가 반지름보다 멀면 맞지 않았습니다.

수정한 코드는 축마다 구 중심이 Rect 범위 안에 있는지 먼저 비교합니다. 범위 밖이면 가까운 끝값을, 범위 안이면 구 중심 좌표를 그대로 써서 세 축을 모두 정한 뒤 가장 가까운 점을 만듭니다. 탄이 사각형 안에 있으면 거리가 0이 되고 바깥이면 가장 가까운 면이나 모서리까지 거리를 재므로, 탄이 Player에 닿는 프레임에 Enter가 들어갑니다.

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

---

[← README](../README.md) | [이전: 03 사막 던전 보스](03-desert-boss.md)
