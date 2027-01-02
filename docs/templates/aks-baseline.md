# aks-baseline

AKS privado con Entra ID + Azure RBAC, sin cuentas locales, auto-upgrade con ventanas de mantenimiento, Defender y Container Insights. Sin `subnetId` / `logAnalyticsWorkspaceId` crea su propia VNet y workspace.

## Arquitectura

```mermaid
flowchart LR
    dev([Operador<br/>Entra ID]) -->|Azure RBAC| api[API server privado]
    subgraph vnet[VNet propia o existente]
      nodes[Node pool system<br/>VMSS, autoscaler, zonas]
    end
    api --- nodes
    nodes -->|egress| lb[Load Balancer Standard]
    aks[Add-ons: Azure Policy,<br/>Secrets Store CSI, Defender] --- api
    api -. diagnostics + Container Insights .-> law[(Log Analytics)]
```

## Seguridad

- `enablePrivateCluster: true`: el API server no tiene IP pública.
- `disableLocalAccounts: true` + `enableAzureRBAC`: todo acceso pasa por Entra ID.
- Auto-upgrade `stable` + `NodeImage`, con ventana de mantenimiento semanal.
- Add-ons Azure Policy, Secrets Store CSI (con rotación) y Defender.
- Diagnostics con `kube-audit-admin` y `guard`.
- VNet propia: NSG base en la subnet de nodos, `defaultOutboundAccess: false` y Network Contributor de la identidad del cluster sobre la subnet.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `clusterName` | `string` | **requerido** | Nombre del cluster; también se usa como DNS prefix y prefijo de la VNet/workspace propios |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `subnetId` | `string` | `''` | Resource ID de una subnet existente para los nodos. Vacío = el template crea su propia VNet |
| `vnetAddressPrefix` | `string` | `"10.240.0.0/16"` | Address space de la VNet propia (solo si subnetId está vacío) |
| `nodeSubnetPrefix` | `string` | `"10.240.0.0/22"` | Prefijo de la subnet de nodos de la VNet propia (solo si subnetId está vacío) |
| `logAnalyticsWorkspaceId` | `string` | `''` | Resource ID del Log Analytics workspace. Vacío = el template crea uno |
| `aadAdminGroupObjectId` | `string` | **requerido** | Object ID del grupo de Azure AD que será admin del cluster |
| `nodeVmSize` | `string` | `"Standard_D4s_v5"` | Valores: `Standard_DS2_v2`, `Standard_D4s_v5`. |
| `nodeCount` | `int` | `3` | Nodos iniciales y mínimo del autoscaler |
| `nodeMaxCount` | `int` | `5` | Máximo de nodos del autoscaler |
| `availabilityZones` | `string[]` | `["1", "2", "3"]` | Zonas de disponibilidad del node pool. Vacío en regiones sin zonas. |
| `kubernetesVersion` | `string` | `"1.36"` | Versión minor de Kubernetes (ej: 1.36). Los patches los aplica el auto-upgrade |
| `maintenanceDayOfWeek` | `string` | `"Sunday"` | Día de la ventana de mantenimiento para upgrades automáticos (cluster y OS de nodos). Valores: `Monday`, `Tuesday`, `Wednesday`, `Thursday`, `Friday`, `Saturday`, `Sunday`. |
| `maintenanceStartTime` | `string` | `"03:00"` | Hora de inicio (UTC, HH:mm) de la ventana de mantenimiento |

## Outputs

| Output | Tipo |
| --- | --- |
| `aksPrivateFqdn` | `string` |
| `aksIdentityPrincipalId` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/aks-baseline.bicep -p bicep/aks-baseline.bicepparam
```

## Notas

- Con VNet propia crea un role assignment (Network Contributor): quien despliega necesita `Microsoft.Authorization/roleAssignments/write`.
- `aadAdminGroupObjectId` del ejemplo es un GUID en ceros: reemplazarlo por el grupo admin real.

---

[← Volver al README](../../README.md)
