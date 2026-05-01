# AKS Workload Identity

## Problem
Avoid using secrets for accessing Azure resources.

## Solution
Use Workload Identity with OIDC federation.

## Command
az aks show --name <aks> --resource-group <rg> --query "oidcIssuerProfile.issuerUrl"

## Benefits
- No secrets
- Secure access
