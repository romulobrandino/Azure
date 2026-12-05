# Azure network topologies

These conceptual diagrams show common Azure networking patterns. They are starting points for understanding traffic flow, not deployment templates.

## Virtual network and subnets

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are --&gt;|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph VNet01["Virtual network - 10.0.0.0/16"]
        subgraph WebSubnet01["Web subnet - 10.0.1.0/24"]
            WebVm01["Web VM"]
        end
        subgraph AppSubnet01["App subnet - 10.0.2.0/24"]
            AppVm01["App VM"]
        end
        WebVm01 -->|"Private traffic"| AppVm01
    end
```

Subnets divide a VNet's address space. Resources can communicate over private IP addresses using VNet routing; network security groups and routes can restrict or redirect traffic.

- Repository reference: [Create VNets](./create-vnets.azcli)
- Microsoft Learn: [Azure Virtual Network overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)

## Hub-and-spoke

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are --&gt;|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph SpokeA02["Spoke A VNet"]
        WorkloadA02["Workload A"]
    end
    subgraph Hub02["Hub VNet"]
        Firewall02["Azure Firewall"]
    end
    subgraph SpokeB02["Spoke B VNet"]
        WorkloadB02["Workload B"]
    end
    SpokeA02 -.->|"VNet peering"| Hub02
    Hub02 -.->|"VNet peering"| SpokeB02
    WorkloadA02 -->|"Forward to firewall"| Firewall02
    Firewall02 -->|"Forward to B"| WorkloadB02
    WorkloadB02 -->|"Return to firewall"| Firewall02
    Firewall02 -->|"Return to A"| WorkloadA02
```

Each spoke peers with the hub. VNet peering is not transitive, so spokes do not communicate through the hub automatically. For the firewall path shown, configure routes in both spoke subnets, allow the traffic in firewall rules, and enable forwarded traffic on the relevant peerings. The arrows show the logical traffic path over those peerings.

- Microsoft Learn: [Hub-and-spoke network topology](https://learn.microsoft.com/azure/networking/design-guide/hub-spoke#spoke-to-spoke-communication-patterns)

## VNet-to-VNet VPN

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are --&gt;|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph VNetA03["VNet A - 10.1.0.0/16"]
        WorkloadA03["Workload A"]
        subgraph GatewaySubnetA03["GatewaySubnet A"]
            GatewayA03["VPN gateway A"]
        end
    end
    subgraph VNetB03["VNet B - 10.2.0.0/16"]
        subgraph GatewaySubnetB03["GatewaySubnet B"]
            GatewayB03["VPN gateway B"]
        end
        WorkloadB03["Workload B"]
    end
    WorkloadA03 -->|"To VNet B"| GatewayA03
    GatewayA03 -->|"Encrypted IPsec tunnel"| GatewayB03
    GatewayB03 -->|"To workload B"| WorkloadB03
```

VPN gateways connect VNets over an encrypted tunnel on the Microsoft network. Use non-overlapping address spaces and configure a gateway subnet and connection for each VNet. The arrows show one direction; the connection also carries return traffic.

- Repository reference: [VNet-to-VNet VPN notes](./vng-active-active-2-vnets.azcli) (incomplete example; not a deployment-ready lab)
- Microsoft Learn: [Configure a VNet-to-VNet VPN connection](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-howto-vnet-vnet-resource-manager-portal)

## Private Endpoint and Private Link

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are --&gt;|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph ConsumerVNet04["Consumer VNet"]
        subgraph ClientSubnet04["Application subnet"]
            App04["Application"]
            Endpoint04["Private endpoint - private IP"]
        end
        Dns04["Azure-provided DNS"]
        App04 -->|"Private traffic"| Endpoint04
        App04 -.->|"DNS query"| Dns04
    end
    Zone04["Linked private DNS zone"]
    PaaS04["Azure PaaS resource"]
    Dns04 -.->|"Resolve private record"| Zone04
    Endpoint04 -->|"Private Link"| PaaS04
```

A private endpoint gives the PaaS resource a private IP address in the consumer VNet. DNS must resolve the resource's hostname to that address: with Azure-provided DNS, link the appropriate private DNS zone to the client VNet; custom DNS requires suitable forwarding. Creating a private endpoint does **not** automatically disable the resource's public access.

This example uses an Azure PaaS resource. A customer-hosted Private Link Service is a different scenario and uses a Standard Load Balancer.

- Repository reference: [Private Link Service lab](./create-a-private-link-service-using-azure-cli.md)
- Microsoft Learn: [Private Endpoint DNS configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)
- Microsoft Learn: [Private Link Service overview](https://learn.microsoft.com/azure/private-link/private-link-service-overview)

## Application Gateway

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are --&gt;|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    Client05["Internet client"]
    PublicIp05["Public frontend IP"]
    subgraph GatewayVNet05["Virtual network"]
        subgraph GatewaySubnet05["Dedicated gateway subnet"]
            Gateway05["Application Gateway"]
        end
        subgraph BackendSubnet05["Backend subnet"]
            BackendA05["Web VM A"]
            BackendB05["Web VM B"]
        end
    end
    Client05 -->|"HTTPS"| PublicIp05
    PublicIp05 -->|"Frontend listener"| Gateway05
    Gateway05 -->|"Backend pool"| BackendA05
    Gateway05 -->|"Backend pool"| BackendB05
```

The public frontend receives client requests. A listener and routing rule send them to healthy members of the backend pool. Application Gateway is deployed in a dedicated subnet separate from workload resources.

- Repository reference: [Application Gateway commands](../../02-azure-commands/networking/application-gateway-commands.md)
- Microsoft Learn: [How Application Gateway works](https://learn.microsoft.com/azure/application-gateway/how-application-gateway-works)
