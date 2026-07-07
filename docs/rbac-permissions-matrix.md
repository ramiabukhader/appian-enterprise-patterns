# RBAC & Permissions Matrix

**Context.** Enterprise applications need access control that is auditable and
easy to reason about. In Appian this is expressed through groups and object
security. The pattern below keeps permissions predictable as the app grows.

## Principles

1. **Grant to groups, never to individuals.** People move; roles persist.
2. **One group per role, one role per responsibility.** Avoid "misc" groups.
3. **Least privilege by default.** Start from Viewer and add up only what a role
   demonstrably needs.
4. **Separate administration from usage.** The people who configure the app are
   not necessarily the people who use it.
5. **Make the matrix a living artifact.** Review it every release.

## Example role model (fictional)

| Group                 | Purpose                                    |
|-----------------------|--------------------------------------------|
| `App Administrators`  | Configure objects, manage groups           |
| `Case Managers`       | Own cases end to end                       |
| `Case Officers`       | Work assigned tasks                        |
| `Approvers`           | Make approval decisions                    |
| `Auditors`            | Read-only, including audit events          |

## Permissions matrix

Legend: **A** = Administrator, **E** = Editor, **V** = Viewer, **–** = No access.

| Object / Capability        | App Admins | Case Managers | Case Officers | Approvers | Auditors |
|----------------------------|:----------:|:-------------:|:-------------:|:---------:|:--------:|
| Application configuration  | A          | –             | –             | –         | –        |
| Case record (create)       | A          | E             | –             | –         | –        |
| Case record (edit)         | A          | E             | E             | –         | –        |
| Case record (view)         | A          | E             | E             | V         | V        |
| Task assignment            | A          | E             | E             | –         | –        |
| Approval decision          | A          | –             | –             | E         | –        |
| Audit events               | A          | V             | –             | –         | V        |
| Reports & dashboards       | A          | V             | V             | V         | V        |

## Design checklist

- [ ] Every object has an explicit security grant (no inherited surprises).
- [ ] No individual users appear in any security role.
- [ ] Administrator rights are limited to a small, named group.
- [ ] Auditors can read everything they must audit and change nothing.
- [ ] Approval authority is separated from case editing (segregation of duties).
- [ ] The matrix is checked into version control and reviewed each release.

## Trade-offs

- More granular roles mean more groups to manage. Consolidate only when two
  roles are genuinely interchangeable.
- Segregation of duties adds friction; that friction is the control working.
