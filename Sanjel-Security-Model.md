```mermaid
classDiagram
class SanjelUser
class UserGroup
class UserPermission
class UserGroupSanjelUser
class UserGroupUserPermission

SanjelUser "1..*" <-- "1"UserGroupSanjelUser
UserGroup "1..*" <-- "1"UserGroupSanjelUser
UserPermission "1..*" <-- "1"UserGroupUserPermission
UserGroup "1..*" <-- "1"UserGroupUserPermission
```