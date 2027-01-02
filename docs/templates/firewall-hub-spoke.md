# firewall-hub-spoke

Hub-spoke con Azure Firewall en el hub y UDR que fuerza todo el egress del spoke a través del firewall. Companion IaC del post [Azure Firewall vs NSGs](https://blog.victorsilva.com.uy/azure-firewall-vs-nsg-hub-and-spoke/).

## Arquitectura

```mermaid
flowchart LR
    subgraph hub[Hub VNet]
      fw[Azure Firewall<br/>threat intel Deny]
    end
    subgraph spoke[Spoke VNet]
      wl[workload-subnet<br/>NSG + UDR 0.0.0.0/0 al firewall]
    end
    wl -->|egress norte-sur| fw
    fw -->|IP pública| internet([Internet])
    hub <-->|peering| spoke
```

## Seguridad

- Defensa en profundidad: el firewall filtra el egress (norte-sur), la NSG del spoke corta SSH/RDP lateral (este-oeste).
- Firewall policy con `threatIntelMode: Deny`.
- Subnet de workload con `defaultOutboundAccess: false`: la única salida es la UDR al firewall.

## Parámetros

| Parámetro | Tipo | Default | Descripción |
| --- | --- | --- | --- |
| `location` | `string` | `resourceGroup().location` | Región de los recursos. Default: la del resource group |
| `namePrefix` | `string` | `"hubspoke"` | Prefijo de nombres de recursos |
| `hubVnetAddressPrefix` | `string` | `"10.0.0.0/16"` | Address space de la VNet hub |
| `hubFirewallSubnetPrefix` | `string` | `"10.0.0.0/26"` | Prefijo de AzureFirewallSubnet (/26 mínimo) |
| `spokeVnetAddressPrefix` | `string` | `"10.1.0.0/16"` | Address space de la VNet spoke |
| `spokeWorkloadSubnetPrefix` | `string` | `"10.1.0.0/24"` | Prefijo de la subnet de workload del spoke |

## Outputs

| Output | Tipo |
| --- | --- |
| `firewallPrivateIp` | `string` |
| `spokeWorkloadSubnetId` | `string` |

## Deploy

```bash
az deployment group create -g <resource-group> \
  -f bicep/firewall-hub-spoke.bicep -p bicep/firewall-hub-spoke.bicepparam
```

## Notas

- Azure Firewall tiene costo por hora aunque no haya tráfico: borrar el resource group después de probar.

---

[← Volver al README](../../README.md)
