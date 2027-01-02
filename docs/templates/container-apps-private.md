# container-apps-private

Container Apps en un environment interno (sin IP pública) + ACR Premium solo por private endpoint. La app hace pull con una user-assigned managed identity. Sin `vnetId` crea su propia VNet; sin `logAnalyticsWorkspaceId`, su propio workspace.

## Arquitectura

```mermaid
flowchart LR
    subgraph vnet[VNet propia o existente]
      client([Cliente en la VNet<br/>allowedIngressCidrs]) --> env
      subgraph aca[aca-subnet /23, delegada]
        env[Environment interno] --> app[Container App]
      end
      subgraph pes[pe-subnet /24]
        pe[Private endpoint<br/>registry]
      end
    end
    app -->|pull con identity AcrPull| pe --> acr[(ACR Premium<br/>sin acceso público)]
    dns[Private DNS<br/>wildcard defaultDomain] -. link .- vnet
    env -. logs .-> law[(Log Analytics)]
```

## Seguridad

- Environment `internal: true`: la app solo es alcanzable desde la VNet.
- Ingress restringido por `allowedIngressCidrs` (PSRule exige al menos uno).
- ACR Premium con `publicNetworkAccess: Disabled`, sin admin user, export deshabilitado.
- User-assigned identity con `AcrPull` creada **antes** que la app, para que el primer pull no falle.
- Private DNS zone con wildcard para resolver `<app>.<defaultDomain>` desde la VNet.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `appName` | `string` | **requerido** | Nombre base de los recursos |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `vnetId` | `string` | `''` | Resource ID de la VNet existente (para linkear las private DNS zones). Vacío = el template crea su propia VNet con las dos subnets |
| `infrastructureSubnetId` | `string` | `''` | Subnet de infraestructura del environment en la VNet existente. Delegada a Microsoft.App/environments, /27 o mayor. Ignorado si vnetId está vacío |
| `privateEndpointSubnetId` | `string` | `''` | Subnet del private endpoint del ACR en la VNet existente. Ignorado si vnetId está vacío |
| `vnetAddressPrefix` | `string` | `"10.253.0.0/22"` | Address space de la VNet propia (solo si vnetId está vacío): /23 para el environment y /24 para private endpoints |
| `containerImage` | `string` | `"mcr.microsoft.com/k8se/quickstart:latest"` | Imagen del contenedor. Para imágenes del ACR privado: <acr>.azurecr.io/<repo>:<tag> |
| `targetPort` | `int` | `80` | Puerto en el que escucha el contenedor |
| `healthProbePath` | `string` | `"/"` | Path HTTP para los probes de liveness y readiness |
| `allowedIngressCidrs` | `string[]` | `[]` | CIDRs con acceso al ingress de la app (ej: subnets de los consumidores). Vacío = toda la VNet |
| `zoneRedundant` | `bool` | `true` | Reparte el environment entre availability zones (sin costo extra; la región tiene que soportar AZ) |
| `minReplicas` | `int` | `2` | Réplicas mínimas de la app (2+ para alta disponibilidad entre zonas) |
| `maxReplicas` | `int` | `5` | Réplicas máximas del autoscaler |
| `logAnalyticsWorkspaceId` | `string` | `''` | Resource ID del Log Analytics workspace. Vacío = el template crea uno |

## Outputs

| Output | Tipo |
| --- | --- |
| `containerAppFqdn` | `string` |
| `environmentStaticIp` | `string` |
| `acrLoginServer` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/container-apps-private.bicep -p bicep/container-apps-private.bicepparam
```

## Notas

- Crea un role assignment (AcrPull): quien despliega necesita `Microsoft.Authorization/roleAssignments/write`.

---

[← Volver al README](../../README.md)
