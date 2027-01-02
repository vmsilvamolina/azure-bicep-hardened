# sql-private

Azure SQL con autenticación solo Entra ID y acceso solo por private endpoint. Defender for SQL, vulnerability assessment y auditing a Azure Monitor. Sin `subnetId` / `vnetId` crea su propia VNet.

## Arquitectura

```mermaid
flowchart LR
    subgraph vnet[VNet propia o existente]
      client([App en la VNet]) --> pe[Private endpoint<br/>sqlServer]
    end
    pe --> sql[(SQL logical server<br/>Entra ID only)]
    sql --- db[(Database)]
    dns[Private DNS zone<br/>privatelink.database] -. link .- vnet
    sql -. auditing .-> mon[Azure Monitor]
```

## Seguridad

- `azureADOnlyAuthentication: true`: no existe login SQL ni password de admin.
- `publicNetworkAccess: Disabled`, TLS 1.2 mínimo.
- Microsoft Defender for SQL + vulnerability assessment (configuración exprés, sin storage account).
- Auditing del server hacia Azure Monitor.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `sqlServerName` | `string` | **requerido** | Nombre del logical SQL server |
| `databaseName` | `string` | **requerido** | Nombre de la base de datos |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `aadAdminObjectId` | `string` | **requerido** | Object ID del admin de Azure AD (usuario o grupo) |
| `aadAdminLogin` | `string` | **requerido** | Nombre del admin de Azure AD |
| `subnetId` | `string` | `''` | Resource ID de una subnet existente para el private endpoint. Vacío = el template crea su propia VNet. Se pasa junto con vnetId |
| `vnetId` | `string` | `''` | Resource ID de la VNet existente (para linkear la private DNS zone). Se pasa junto con subnetId |
| `vnetAddressPrefix` | `string` | `"10.251.0.0/24"` | Address space de la VNet propia (solo si subnetId está vacío) |
| `skuName` | `string` | `"S0"` | Valores: `Basic`, `S0`, `S1`, `GP_Gen5_2`. |

## Outputs

| Output | Tipo |
| --- | --- |
| `sqlServerFqdn` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/sql-private.bicep -p bicep/sql-private.bicepparam
```

## Notas

- `aadAdminObjectId` / `aadAdminLogin`: usuario o grupo de Entra ID que administra el server. El ejemplo usa un GUID en ceros: reemplazarlo antes de desplegar.

---

[← Volver al README](../../README.md)
