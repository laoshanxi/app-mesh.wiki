# Background
JWT authentication is a popular authentication method for HTTP service and client, App Mesh implemented a JWT Server with RBAC (role based access control) and this service can be used to build a JWT server for other systems. detail design refer to [JWT Design](https://github.com/laoshanxi/app-mesh/blob/main/doc/JWT_DESC.md)

# Solution
App Mesh can manage bellow concepts:
1. Users
2. Roles
3. Groups
4. Permissions

And provide bellow APIs for security:

[POST] /appmesh/login: JWT authenticate login

[POST] /appmesh/auth: JWT token and permission authenticate


