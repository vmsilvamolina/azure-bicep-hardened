# webapp-redis

Web App + Azure Cache for Redis. La clave de Redis vive en Key Vault y la app la lee por Key Vault reference con su managed identity: no hay secretos en `appSettings`.

## Arquitectura

```mermaid
flowchart LR
    user([Cliente]) -->|HTTPS| app[Web App<br/>managed identity]
    app -->|TLS 1.2, puerto SSL| redis[(Azure Cache for Redis)]
    app -->|Key Vault reference<br/>rol Key Vault Secrets User| kv[Key Vault<br/>RBAC, purge protection]
    kv -. secreto redis-primary-key .- redis
    redis -. diagnostics opcional .-> law[(Log Analytics)]
```

## Seguridad

- La connection string de Redis se resuelve con `@Microsoft.KeyVault(SecretUri=...)`; el valor nunca queda en el template ni en la configuración de la app.
- Key Vault vía `modules/key-vault.bicep`: RBAC-only, soft-delete, purge protection, firewall en `Deny`.
- Rol `Key Vault Secrets User` asignado solo a la identidad de la app.
- Redis con `enableNonSslPort: false` y `minimumTlsVersion: 1.2`.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `appName` | `string` | **requerido** | Nombre base de los recursos (plan, web app, Redis, Key Vault) |
| `appServicePlanSku` | `string` | `"S1"` | SKU del App Service Plan |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `redisSku` | `string` | `"Standard"` | Valores: `Basic`, `Standard`, `Premium`. |
| `redisCapacity` | `int` | `1` | Tamaño del cache dentro del SKU (0-6) |
| `logAnalyticsWorkspaceId` | `string` | `''` | Resource ID del Log Analytics workspace (opcional, vacío = sin diagnostics) |

## Outputs

| Output | Tipo |
| --- | --- |
| `webAppHostName` | `string` |
| `keyVaultUri` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/webapp-redis.bicep -p bicep/webapp-redis.bicepparam
```

## Notas

- Crea un role assignment: quien despliega necesita `Microsoft.Authorization/roleAssignments/write` sobre el resource group.

---

[← Volver al README](../../README.md)
