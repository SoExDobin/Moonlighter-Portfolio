# 05 Collider 참조 해제

[← README](../README.md) | [이전: 04 탄막 충돌 판정](04-collision.md)

기술: CCollisionManager, Remove_Collider, 겹침 목록, 참조 카운트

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
