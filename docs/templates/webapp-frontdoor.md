# webapp-frontdoor

Web App publicada detrás de Azure Front Door Premium con WAF en modo Prevention. El origin solo acepta tráfico de *tu* Front Door: no se puede saltear el WAF pegándole directo a `*.azurewebsites.net`.

## Arquitectura

```mermaid
flowchart LR
    user([Cliente]) -->|HTTPS| afd[Front Door Premium<br/>endpoint + route]
    waf[WAF policy<br/>Prevention<br/>DefaultRuleSet 2.1 + BotManager] --- afd
    afd -->|service tag AzureFrontDoor.Backend<br/>+ header X-Azure-FDID| app[Web App]
    bypass([Acceso directo]) -.->|403| app
```

## Seguridad

- `ipSecurityRestrictions` con default `Deny`: solo entra el service tag `AzureFrontDoor.Backend` **y** con el header `X-Azure-FDID` igual al ID de este perfil (el service tag solo no alcanza: lo comparten todos los Front Door).
- WAF con `Microsoft_DefaultRuleSet` 2.1 y `Microsoft_BotManagerRuleSet` 1.0 en modo `Prevention`.
- Reemplaza a Front Door classic (en retiro) del template ARM original.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `appName` | `string` | **requerido** | Nombre base de los recursos (plan, web app, perfil de Front Door) |
| `frontDoorEndpointPrefix` | `string` | **requerido** | Prefijo único para el endpoint de Front Door |
| `frontDoorSku` | `string` | `"Premium_AzureFrontDoor"` | Valores: `Standard_AzureFrontDoor`, `Premium_AzureFrontDoor`. |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |

## Outputs

| Output | Tipo |
| --- | --- |
| `frontDoorEndpointHostName` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/webapp-frontdoor.bicep -p bicep/webapp-frontdoor.bicepparam
```

---

[← Volver al README](../../README.md)
