---
title: Homelab
---

_yes homelab._

## Hardware

Everything runs on a single HP EliteDesk 800 G5 SFF.

| Component | Specification                                  |
| --------- | ---------------------------------------------- |
| OS        | Ubuntu Server                                  |
| CPU       | Intel i5-9500                                  |
| RAM       | 32 GB                                          |
| Drives    | 120 GB SATA SSD, 250 GB NVMe SSD, 2 × 3 TB HDD |

## Storage Configuration

| Drive                    | Drive Type | Size         | Type                | Usage                |
| ------------------------ | ---------- | ------------ | ------------------- | -------------------- |
| **Kingston SH100S3120G** | SATA       | **120 GB**   | LVM                 | _Ubuntu Server_      |
| **Samsung SSD 970 EVO**  | SSD        | **250 GB**   | ext 4               | _VMs and containers_ |
| **WD Red Plus**          | HDD        | **2 × 3 TB** | ZFS Mirror (Raid 1) | _Data storage_       |
