# webapp

App Service mínimo con HTTPS obligatorio, TLS 1.2, FTPS-only, managed identity y diagnostics opcionales a Log Analytics.

## Arquitectura

```mermaid
flowchart LR
    user([Cliente]) -->|HTTPS| app[Web App<br/>httpsOnly, TLS 1.2]
    plan[App Service Plan] --- app
    app -. diagnostics opcional .-> law[(Log Analytics)]
```

## Seguridad

- `httpsOnly: true`, `minTlsVersion: 1.2`, `ftpsState: FtpsOnly`.
- Managed identity `SystemAssigned` para acceder a otros recursos sin secretos.
- `clientAffinityEnabled: false`, `alwaysOn`, `http20Enabled` y health check en `/health`.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `webAppName` | `string` | **requerido** | Nombre base del recurso webapp |
| `sku` | `string` | `"S1"` | SKU del App Service Plan |
| `location` | `string` | `resourceGroup().location` | Ubicación de los recursos |
| `logAnalyticsWorkspaceId` | `string` | `''` | Resource ID del Log Analytics workspace (opcional, vacío = sin diagnostics) |

## Outputs

| Output | Tipo |
| --- | --- |
| `webAppHostName` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/webapp.bicep -p bicep/webapp.bicepparam
```

---

[← Volver al README](../../README.md)
