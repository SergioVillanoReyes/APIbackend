# APIbackend

API REST en **.NET 10** con registro de usuarios, inicio de sesión y autenticación
JWT. Utiliza SQL Server y Entity Framework Core para persistencia.

## Cómo ejecutar

Requiere .NET SDK 10 y una instancia accesible de SQL Server.
Ejecuta los comandos desde la raíz del repositorio.

1. Configura la conexión y los valores JWT con **User Secrets**, siguiendo la
   [guía de configuración](docs/features/authentication/README.md#configuración-de-secretos-de-desarrollo).
   Se requieren `ConnectionStrings:DefaultConnection`, `Jwt:Issuer`,
   `Jwt:Audience` y `Jwt:SigningKey` (al menos 32 bytes UTF-8).
   No guardes credenciales reales en archivos versionados.
2. Prepara el esquema con las
   [migraciones documentadas](docs/features/authentication/README.md#crear-o-actualizar-el-esquema).
   Revisa la base de destino antes de aplicarlas: la API no aplica migraciones
   al arrancar.
3. Restaura, compila e inicia:

   ```bash
   dotnet restore APIbackend.slnx
   dotnet build APIbackend.slnx --no-restore
   dotnet run --project src/WebApi/WebApi.csproj --launch-profile http
   ```

La API queda disponible en `http://localhost:5186`. El perfil HTTP también
permite acceso desde la red local mediante la IP del equipo, para desarrollo.
El documento OpenAPI está en `http://localhost:5186/openapi/v1.json`.

Puedes probar `POST /api/auth/register`, `POST /api/auth/login` y
`GET /api/auth/me` con la
[colección de Postman](docs/features/authentication/authentication.postman_collection.json).
La ruta `/me` requiere un token Bearer obtenido al iniciar sesión.

## Arquitectura

El proyecto sigue **Clean Architecture**, con responsabilidades por capa:

| Proyecto | Responsabilidad |
| --- | --- |
| `src/Domain` | Entidades de negocio; sin dependencias externas. |
| `src/Application` | Casos de uso, validaciones, DTOs y contratos; depende de Domain. |
| `src/Infrastructure` | Implementa los contratos con EF Core, SQL Server, PBKDF2 y JWT; depende de Application y Domain. |
| `src/WebApi` | Minimal APIs, configuración e inyección de dependencias, autenticación y respuestas HTTP; depende de Application e Infrastructure. |

Application define las interfaces que necesita e Infrastructure las implementa.
WebApi conecta las implementaciones mediante inyección de dependencias.
El desarrollo se guía por especificaciones (SDD) en `docs/features/`.
Consulta el [mapa de autenticación](docs/features/authentication/map.md) y las
[reglas de arquitectura](AGENTS.md#3-clean-architecture-y-reglas-de-dependencias).

## Pruebas

```bash
dotnet test tests/Application.Tests/Application.Tests.csproj
dotnet test tests/WebApi.IntegrationTests/WebApi.IntegrationTests.csproj
```

Las pruebas de integración requieren Docker activo y crean un SQL Server efímero
con Testcontainers.
