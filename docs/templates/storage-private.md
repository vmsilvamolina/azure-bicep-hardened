# storage-private

Storage Account sin acceso público, alcanzable solo por private endpoint de blob. Sin `subnetId` / `vnetId` crea su propia VNet.

## Arquitectura

```mermaid
flowchart LR
    subgraph vnet[VNet propia o existente]
      client([Cliente en la VNet]) --> pe[Private endpoint<br/>blob]
    end
    pe --> sa[(Storage Account<br/>publicNetworkAccess Disabled)]
    dns[Private DNS zone<br/>privatelink.blob] -. link .- vnet
    internet([Internet]) -.->|bloqueado| sa
```

## Seguridad

- `publicNetworkAccess: Disabled`, `networkAcls.defaultAction: Deny`, `allowBlobPublicAccess: false`.
- `allowSharedKeyAccess: false`: solo Entra ID (RBAC), sin account keys.
- TLS 1.2 mínimo, SKU `Standard_ZRS`, soft-delete de blobs y contenedores (7 días).
- VNet propia: subnet del private endpoint con NSG base y `defaultOutboundAccess: false`.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `storageAccountName` | `string` | **requerido** | Nombre global del storage account: 3-24 caracteres, minúsculas y números |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `subnetId` | `string` | `''` | Resource ID de una subnet existente para el private endpoint. Vacío = el template crea su propia VNet. Se pasa junto con vnetId |
| `vnetId` | `string` | `''` | Resource ID de la VNet existente (para linkear la private DNS zone). Se pasa junto con subnetId |
| `vnetAddressPrefix` | `string` | `"10.252.0.0/24"` | Address space de la VNet propia (solo si subnetId está vacío) |

## Outputs

| Output | Tipo |
| --- | --- |
| `storageAccountId` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/storage-private.bicep -p bicep/storage-private.bicepparam
```

---

[← Volver al README](../../README.md)
