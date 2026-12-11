# Building a Raspberry Pi NAS

In this repo I describe my experience building a Homelab NAS starting from a Raspberry Pi. The guide is meant to be reproducible on similar setups and is divided into parts by topic, listed and linked in the table below. 

The goal for me was to have several services on this machine, namely: Samba shares for a small group and Immich for photo library management. Future services might be added, and this guide updated accordingly. 

Some of these things may not be relevant to you, so you can skip through them.    

> [!WARNING]
> Read these guides critically and adapt to your system as needed. Some of this text and necessary steps/checks were co-authored with Claude Haiku 5.5: I have checked all steps, corrected and reworded most things that rubbed me the wrong way: any mistakes and inconsistencies are for me to own.

## The guides

| Part | Document                                     | Content                                                                       |
| ---- | -------------------------------------------- | ----------------------------------------------------------------------------- |
| 1    | [Host Preparation](./01-host-preparation.md) | Base image, Software before OMV, OMV install, Drive seating and testing, RAID |
| 2    | [Samba Shares](./02-samba.md)                | Creation of users, Shared Folders, Quotas, Access Controls                    |
| 3    | [Immich](./03-immich.md)                     | Immich                                                                        |
| 4    | [Optional extras](./04-optional.md)          | Undervoltage metrics for Prometheus, Radxa Penta hardware notes               |
