---
id: node-data-snapshots
title: Node Data Snapshots
sidebar_label: Node Data Snapshots
sidebar_position: 3
description: Node Data Snapshots
---

## Overview

**NEAR Protocol no longer directly provides public blockchain snapshots (e.g., via S3 buckets or public cloudfront endpoints).** This policy change means node operators should use alternative methods for acquiring historical data for syncing.

The **FREE SNAPSHOT SERVICE BY FASTNEAR WAS DEPRECATGED ON JUNE 1ST, 2025.** Therefore, node operators should no longer rely on this service. While FastNear may offer other services, users should consult [FastNear's documentation](https://docs.fastnear.com/docs/snapshots) for their current offerings.

We strongly recommend all node operators to use [Epoch Sync](../intro/epoch_sync.md) when possible, as it provides a more reliable and consistent sync experience from genesis. Alternatively, for historical on-chain data analysis, consider leveraging the [BigQuery Public Dataset](../data-infrastructure/big-query.md).

Before you start running a node, you must first sync with the network. This means your node needs to download all the headers and blocks that other nodes in the network already have. With the discontinuation of direct public snapshots from NEAR, `Epoch Sync` and other third-party solutions are the primary methods for accelerating this process. You can often speed up this process by downloading a recent data snapshot.

If you choose to use third-party snapshots, exercise caution and verify their freshness. Snapshots that are too old (e.g., many hours or days behind) may result in your node discarding the snapshot and performing a full state sync, or encountering errors like `Unexpected state response (wrong sender)`. A snapshot delay of up to 8 hours is generally acceptable, as your node will catch up the remaining blocks via regular sync.

When using a manually downloaded snapshot, ensure that the `disable_epoch_sync_for_bootstrapping` parameter in your `config.json` is set to `true` to prevent conflicts with Epoch Sync mechanisms.

For detailed instructions on configuring your node, please refer to the [State Sync Configuration](/rpc/state-sync.md) for GCS-based state sync. For general node setup, consult the [Node Setup Guide](/docs/validator/setup/initial-setup.md).
