# Background
JWT authentication is a popular authentication method for HTTP service and client, App Mesh implemented a JWT Server with RBAC (role based access control) and this service can be used to build a JWT server for other systems. detail design refer to [JWT Design](https://github.com/laoshanxi/app-mesh/blob/main/doc/JWT_DESC.md)

# Solution
App Mesh can manage bellow concepts:
1. Users
2. Roles
3. Groups
4. Permissions

Bellow APIs for security:

Method | URI | Body/Headers | Desc
---|---|---|---
POST| /appmesh/login | UserName=base64(uname) <br> Password=base64(passwd) <br> Optional: <br> ExpireSeconds=600 | JWT authenticate login
POST| /appmesh/auth | curl -X POST -k -H "Authorization:Bearer ZWrrpKI" https://127.0.0.1:6060/appmesh/auth <br> Optional: <br> AuthPermission=permission_id | JWT token and permission authenticate
POST| /appmesh/user/admin/passwd | NewPassword=base64(passwd) | Change user password
POST| /appmesh/user/user/lock | | admin user to lock a user
POST| /appmesh/user/user/unlock | | admin user to unlock a user
PUT | /appmesh/user/usera | | Add usera to Users
DEL | /appmesh/user/usera | | Delete usera
GET | /appmesh/users | | Get user list
GET | /appmesh/roles | | Get role list
POST| /appmesh/role/roleA | | Update roleA with defined permissions
DELETE| /appmesh/role/roleA | | Delete roleA
GET | /appmesh/user/permissions |  | Get user self permissions, user token is required in header
GET | /appmesh/permissions |  | Get all permissions
GET | /appmesh/user/groups |  | Get all user groups
GET | /appmesh/metrics | | Get Prometheus exporter metrics (this is not scrap url for prometheus server)




