# System Design: RBAC vs ABAC

> Part of the [System Design](../index.md) series. For implementation details, see the auth notes folder.

---

## Authorization vs Authentication

**Authentication:** who are you? (login, tokens)
**Authorization:** what are you allowed to do? (this file covers authorization)

---

## RBAC (Role-Based Access Control)

Permissions are assigned to **roles**; users are assigned to roles. A user's permissions are the union of permissions across all their roles.

```
Roles:
  viewer     → [read:posts, read:comments]
  editor     → [read:posts, write:posts, read:comments, write:comments]
  admin      → [read:*, write:*, delete:*]

Users:
  alice → [editor]
  bob   → [viewer, editor]   ← multiple roles
  carol → [admin]
```

**Hierarchy:** roles can inherit from other roles. `editor` inherits `viewer`'s permissions plus adds write access. Models organizational hierarchies naturally.

### Where RBAC Is Enforced

**API level:** check roles before the handler runs.
```python
@require_role("admin")
def delete_user(user_id):
    ...
```

**Data level (row-level security):** a user can only see their own data, not all users'. Postgres RLS policies enforce this at the database layer.

**UI level:** hide buttons the user can't use. Never rely on this alone — always enforce server-side.

### RBAC Limitations

**Role explosion:** as access patterns grow more granular, you need more roles. `editor`, `senior_editor`, `editor_for_region_1`, `editor_for_draft_only`... The role table becomes unmanageable.

**Context-blindness:** RBAC can't express "Alice can edit her own posts but not others'." That requires attribute-based logic.

---

## ABAC (Attribute-Based Access Control)

Access is granted based on **attributes** of the subject (user), resource, action, and environment. Policies are boolean expressions over these attributes.

```
Policy: allow if
  subject.role == "editor"
  AND resource.owner_id == subject.id
  AND action IN ["read", "write"]
  AND environment.time BETWEEN 09:00 AND 18:00
```

**More expressive than RBAC:** can express:
- "Users can only access data from their own country"
- "Managers can approve expenses up to $1,000; directors up to $10,000"
- "Only during business hours from corporate IPs"
- "Users can edit their own posts but not others'"

### ABAC Tradeoffs

| | RBAC | ABAC |
|---|---|---|
| Simplicity | Simple to understand, audit | Complex policy expressions |
| Expressiveness | Limited to roles | Arbitrary attribute combinations |
| Performance | Fast (role lookup) | Policy evaluation can be expensive |
| Auditability | Easy ("what can admin do?") | Harder (requires policy simulation) |
| Use when | Clear role hierarchy, limited access patterns | Fine-grained, context-dependent access |

---

## ReBAC (Relationship-Based Access Control)

Access is based on the **relationship** between the user and the resource in a graph. Used by Google (Zanzibar), which powers Docs/Drive/YouTube permissions.

```
User A → (owner of) → Document X
User B → (editor of) → Document X
User C → (member of) → Team Y → (editor of) → Document X
```

"Can User C edit Document X?" — traverse the graph: C is in Team Y, Team Y has editor rights on X → yes.

**Used when:** sharing and permissions are hierarchical and relationship-driven (Google Docs sharing model, GitHub org/repo/team permissions, Figma file sharing).

**OSS implementations:** OpenFGA (Okta), SpiceDB (Authzed).

---

## Practical Pattern

Most systems use **RBAC as the base + some ABAC rules for resource ownership:**

```python
def can_edit_post(user, post):
    # RBAC: admin can edit anything
    if "admin" in user.roles:
        return True
    # ABAC: editors can only edit their own posts
    if "editor" in user.roles and post.owner_id == user.id:
        return True
    return False
```

Encode ownership rules in the data model (every resource has an `owner_id` or `team_id`), enforce them in service layer, and use RBAC roles for elevated access overrides.
