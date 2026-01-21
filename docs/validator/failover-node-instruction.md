---
id: failover-node-instruction
title: Failover/backup node instruction
sidebar_label: Failover/backup node instruction
sidebar_position: 10
---

# How to set up Failover/Backup node

## Overview
### Important Note

* Once a node becomes a validator node and begins tracking a specific shard, it cannot be reverted to track all shards.

* During the failover process, a node operator may lose one RPC node when the node transitions to a validator node (option 1). This is a known issue, and it is on the team's roadmap for resolution.

* Switching a validator node from an active role to a backup/standby role is not currently supported or tested. Attempting this can lead to errors such as "NotAValidator". The failover instructions are designed solely for transitioning a backup node to an active validator.