# Lab 04 — Virtual Networking (Hub-Spoke Topology)

## Overview
This lab demonstrates a hub-and-spoke virtual network architecture with VNet peering and network security groups, following Azure best practices for enterprise network design.

## What This Lab Covers (AZ-104 Skills)
- Creating virtual networks with custom address spaces
- Configuring subnets including Azure Bastion subnet
- Implementing Network Security Groups (NSGs) with security rules
- Setting up VNet peering (hub-to-spoke and spoke-to-hub)
- Understanding traffic flow and security boundaries

## Architecture
```
Hub VNet (10.0.0.0/16)
├── AzureBastionSubnet (10.0.1.0/26)
└── snet-hub-default (10.0.2.0/24)
    ↕️ [VNet Peering]
Spoke VNet (10.1.0.0/16)
└── snet-spoke-workload (10.1.1.0/24) + NSG
```

## Resources Deployed
- 2x Virtual Networks (hub and spoke)
- 1x Network Security Group with inbound rules
- 2x VNet Peering connections (bidirectional)

## Deployment Instructions

### Prerequisites
- Azure CLI installed
- Active Azure subscription
- Bicep CLI (comes with Azure CLI)

### Deploy
```bash
# Login to Azure
az login

# Create resource group
az group create --name rg-az104-networking --location eastus

# Deploy the Bicep template
az deployment group create \
  --resource-group rg-az104-networking \
  --template-file main.bicep \
  --verbose
```

### Verify
1. Go to Azure Portal → Virtual Networks
2. Check VNet peering status (should show "Connected")
3. Review NSG rules in the spoke subnet

### Clean Up
```bash
az group delete --name rg-az104-networking --yes --no-wait
```

## Key Learning Points
- Hub-spoke topology enables centralized security and connectivity
- VNet peering allows private IP communication between VNets
- NSGs provide subnet-level security with priority-based rules
- Azure Bastion subnet requires /26 or larger address space

## Related AZ-104 Exam Objectives
- Configure virtual networks (25-30% of exam)
- Implement and manage virtual networking
- Configure network security groups
- Configure VNet peering