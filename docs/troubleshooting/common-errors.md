id: common-errors
title: Common Node Errors and Solutions
sidebar_label: Common Node Errors and Solutions
description: Common Node Errors and Solutions
---

***How can I check if my CPU supports all the needed features?***

Verify CPU feature support by running the following command on Linux:

```
lscpu | grep -P '(?=.*avx )(?=.*sse4.2 )(?=.*cx16 )(?=.*popcnt )(?=.*sha_ni )' > /dev/null \
  && echo "Supported" \
  || echo "Not supported"
```

***My node is looking for peers on guildnet, testnet, and mainnet. Why?***

This is a known logging issue. The node should find peers from the same chain. This prints as a warning message as the node checks for peers from the same chain.

***I don’t have the normal number of peers, and see missing blocks?***

Normally, a node should find 12 to 15 peers. If your node’s peer count is low and you see missing blocks, you may try restarting the node to reset your peers.

***My node does not have enough peers and some peers are down.***

Cause: My node has the average number of peers (12-15) and x number of peers are down (such during protocol upgrade when these nodes upgrade late and are kicked), the blocks can be missed.

Solution:
Restart your node and try to find new peers. A bad performing peer that is close to your node may cause your node to miss blocks. If a peer is malicious, you can consider using `"blacklist": ["IP"]` in the `config.json` to ban the peer.


***My node cannot find any peers or has one peer.***

Cause 1: Depending on who the first peer is and if there are other peers close to them, the node is not able to find more peers.

Solution: This can be fixed by a restart of the node.

Cause 2: The bootnodes, defined in the `config.json` can be full and are not accept more connections.

Solution: You can potentially add any node into the `config.json` and use that node as a bootnode to find more peers.

Cause 3: Connected to a node that has just connected to the network and doesn’t have up-to-date peers.

Solution: Restart your node to find a different peer. You can potentially add any node into the config and use that node to find more peers.


***My node can't sync state or stuck in a sync state loop.***

Cause: Potentially use a wrong nearcore release.

Solution: Fix the nearcore release: https://github.com/near/nearcore/releases, and please also check the details on the node setup.

***My node is stuck on a block.***

Cause: This usually occurs in the beginning of an epoch, where the block processing time may increase.

Solution: Restarting the node usually improves the situation.

***My node shows "Mailbox closed" when the node crashes.***

Cause 1: Corrupt State

Solution: There is an issue with the DB. Download the latest snapshot and resync the node, or sync from your backup node if you have a backup node.

Cause 2: Block Height Mismatch

Solution: There is an issue with peers. The node has banned all the peers for a period of time, and is related to the peers not being properly terminated: https://github.com/near/nearcore/issues/5340. For the node operator, search in the log to see there is a thread panic.  If there’s panic, then store your DB from a snapshot. If there is no panic, restart your node.


***My node shows "Mailbox closed" when the node is running.***

Cause: Unclear

Solution: Restart the node.

***My node is banning peers for block height fraud.***

Cause: It’s possible that your peer network connection is slow or unstable or that the data center has an issue. The peers don’t send you block headers faster enough.

Solution: If your node is running fine, do nothing. Unless your peers are all banned, and go to the next issue.


***All your peers are banned because of block height fraud.***

Cause: It’s possible that your peer network connection is slow or unstable or that your datacenter has an issue. If you have 0 bps frequently, this usually indicates a connectivity issue.
The peers are not sending your node block headers faster enough. Your node can start banning your peers due to your node falling behind (not being synced).

Solution: Fix your network connection. In the `config.json`, you can change the `ban_window` to 1 second to avoid banning peers.

***If your node is yet not synced, and you’ve proposed and the node shows many different errors (DB not found, Mailbox closed etc).***

Cause: Your node is not synced. Please wait for the node to fully synced before proposing.

Solution: Be fully synced, Wait 2 epochs and then ping again.


***When the main node failsover to the backup node, the back node is having issues and is falling behind and missing all blocks.***

Cause: This issue happens frequently due to the config.json in the backup node isn’t set up properly.

Solution: The backup node should track all shards. The default config.json during initialization has `"tracked_shards": []`. Please update the `config.json` to include `"tracked_shards": [0]` in both the primary and backup node. You must make this update to both the primary node and backup node.


***My node sends many request and has memory usage spike.***

Cause: This is infrequently observed but sometimes happens. A node starts to send too many requests and causes memory usage spikes, then it is stuck after 10 minutes and runs out of memory.

Solution: Restart the node.

### Validator Node Sync Issues Post-Upgrade (Chain Error(InvalidChunkHeight) / Node has not caught up yet)

**Problem:** After upgrading a validator node (especially for newly assigned shard producers), the node may get stuck syncing and log errors such as `WARN chunks: Error processing partial encoded chunk: ChainError(InvalidChunkHeight)` and `ERROR near: Unwrap error: Other: Node has not caught up yet`. Additionally, logs might repeatedly show `INFO near_client::info: Catchup Status - shard sync status: Shard X done, next blocks to catch up: done sync_hash=... sync_height=...` for prolonged periods, even when the node is stuck.

**Causes:**
*   **Incomplete or Corrupt State:** The node's database or state for a specific shard might have become inconsistent or corrupted during the upgrade or due to an unexpected shutdown. This is particularly relevant for shard producers.

*   **Network or Peer Issues:** The node might be struggling to receive chunk data for its assigned shard from peers, leading to `InvalidChunkHeight` if expected chunks are missing or malformed.

*   **Catchup State Misinterpretation:** If the `Shard X done` message is repeating for days while the node is stuck at a particular block, it suggests an internal inconsistency where the client believes the shard is caught up, but cannot advance the chain due to other issues.

**Solutions / Troubleshooting:**

1.  **Verify Node Status & Version:** Ensure the `nearcore` binary is the correct version for the network and that the upgrade was successful.
2.  **Check `config.json`:** Confirm the `tracked_shards` configuration, especially if the node is a shard producer.
3.  **Review Debug Pages:**
    *   Access `/debug/sync` (refer to [Debug RPC and Debug Pages](/docs/validator/debug-rpc-and-debug-pages)) to get a detailed view of header sync, block sync, and catchup status. Look for anomalies in blocks remaining or shard catchup.

*   Access `/debug/chain_chunk` (refer to [Debug RPC and Debug Pages](/docs/validator/debug-rpc-and-debug-pages)) to inspect individual chunks and blocks, checking when chunks were requested, downloaded, and processed. This can help pinpoint if specific chunks are consistently failing.
4.  **Log Analysis:** A continuously repeating `Shard X done` log message while the node is stuck indicates a potential issue where the client believes the shard is processed but cannot progress. This is often linked to underlying `InvalidChunkHeight` errors.
5.  **Restart Node:** A simple restart can sometimes resolve temporary network or state inconsistencies.
6.  **Snapshot Recovery (Severe Cases):** If the node remains stuck or repeatedly logs `ChainError(InvalidChunkHeight)`, it may indicate a deeper corruption.

*   Stop the node.

*   Remove Data Directory: `rm -Rf ~/.near/<NETWORK_ID>/data`
    *   Download Latest Snapshot: Follow instructions in [Syncing Data with Snapshot](/docs/validator/guide#sync-data-with-snapshot) or similar guides. This will resync the node from a known good state.

*   Restart the node.
7.  **Monitor Peers:** Ensure adequate and healthy peers, as connectivity issues can exacerbate sync problems. Refer to the "My node does not have enough peers" section in this document.

***What are the causes of a node’s corrupt state?***

- Late upgrade due to a different protocol version transition
- Incorrectly stopping the node. The node needs to write the latest updates to disk to keep DB in a consistent state.
- Bad snapshots: Please raise the issue on [Zendesk](https://near-node.zendesk.com/hc/en-us/requests/new) to alert us.
- DB migration known issue: If you stop the DB migration, the node will end up in a corrupt state.

***My node shows inconsistent DB State or DB Not Found.***

Cause: Inconsistent DB state, DB not found are usually related to a corrupt state (see above). This can manifest as an endless synchronization loop, where the node constantly downloads blocks but never completes syncing, with disk usage fluctuating (e.g., increasing significantly, then decreasing as data is deleted). This specific behavior often indicates a severely corrupted database, potentially due to an interrupted database migration.

Solution:
1.  **Initial Attempt (for minor inconsistencies):** Restart the node.
2.  **For Persistent or Severe Issues (e.g., endless sync loop, disk usage cycling):** Your database may be corrupted, possibly due to an interrupted database migration.

*   **Check for interrupted database migration:** Refer to the "Safe database migrations" section in [Database Migrations](/docs/maintenance/db-migrations.md) for details on how to check for and recover from an interrupted migration using a local snapshot. This is the most effective recovery method if a migration was indeed interrupted.

*   **If local recovery is not possible or insufficient:** Download the latest snapshot and resync the node. You can find instructions on [Node Data Snapshots](/intro/node-data-snapshots).

***My node is missed blocks in the beginning of epochs.***

Cause: Usually blocks can be missed in the beginning of epochs due to garbage collection. However, the node usually catches up during the epoch and is not kicked.

Solution: Waiting for the node to try to catch up. If you are kicked, then try to rejoin.

***What’s a typical incident recovery plan on mainnet with a primary validator node and a secondary node***

1. Copy over validator_key.json to secondary node
2. Stop the primary node
3. Stop the secondary node
4. Restart the secondary node


***What happens in a typical validator / RPC node upgrade process?***

1. DB Migration (optional if the release contains a DB migration)
2. Finding Peers
3. Download Headers to 100%
4. State Sync
5. Download Blocks

***What happens in a typical archival node upgrade process?***

Since archival node needs all blocks, it will download blocks directly after downloading headers.

1. DB Migration (optional if the release contains a DB migration)
2. Finding Peers
3. Download Headers to 100%
4. Download Blocks


## Still seeing an issue with your node?
Please find a Bug Report on Zendesk, https://near-node.zendesk.com/hc/en-us/requests/new, to the NEAR team, and attach your logs.
