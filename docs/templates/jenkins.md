# jenkins

VM Linux con Jenkins instalado por Custom Script Extension (`install-jenkins.sh`). Acceso SSH solo desde un CIDR conocido y solo con clave.

## Arquitectura

```mermaid
flowchart LR
    admin([Admin<br/>allowedSshSourceCidr]) -->|SSH 22| pip[IP pública]
    user([Usuarios]) -->|HTTPS 443| pip
    pip --> nic[NIC] --> vm[VM Jenkins<br/>solo SSH key]
    subgraph vnet[VNet 172.16.0.0/16]
      nic
    end
    nsg[NSG<br/>allow SSH desde CIDR<br/>allow 443<br/>deny SSH/RDP lateral] --- vnet
```

## Seguridad

- `disablePasswordAuthentication: true`: solo clave pública SSH.
- NSG (vía `modules/nsg.bicep`): SSH solo desde `allowedSshSourceCidr`, HTTPS desde Internet, y deny de SSH/RDP saliente hacia la VNet (anti movimiento lateral).
- Subnet con `defaultOutboundAccess: false`.
- Sin dependencias de artifacts de marketplace externos: el script de instalación está en el repo.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `vmName` | `string` | `"vm-jenkins"` | Nombre de la VM (prefijo de otros recursos) |
| `vmSize` | `string` | `"Standard_B2s"` | Tamaño de la VM |
| `adminUsername` | `string` | `"jenkinsadmin"` | Usuario administrador |
| `adminSshPublicKey` | `string` | **requerido** | Clave pública SSH del administrador |
| `allowedSshSourceCidr` | `string` | **requerido** | CIDR permitido para acceso SSH — nunca 0.0.0.0/0 en producción |
| `dnsPrefix` | `string` | `parameters('vmName')` | Prefijo DNS único para la IP pública |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `logAnalyticsWorkspaceId` | `string` | `''` | Resource ID del Log Analytics workspace (opcional, vacío = sin diagnostics) |

## Outputs

| Output | Tipo |
| --- | --- |
| `jenkinsPublicFqdn` | `string` |
| `vmManagedIdentityPrincipalId` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/jenkins.bicep -p bicep/jenkins.bicepparam
```

## Notas

- `allowedSshSourceCidr` no tiene default a propósito: nunca `0.0.0.0/0`.

---

[← Volver al README](../../README.md)
