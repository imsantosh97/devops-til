# Terraform State Locking

## Problem
Multiple users corrupt state.

## Solution
Use Azure Blob backend with locking.

## Command
terraform force-unlock <lock-id>

## Key Point
Uses blob lease for locking.
