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

Cause:
1.  **Nearcore Release Regression:** A known regression in older `nearcore` versions (e.g., 2.10.3 without a specific patch) caused state sync performance issues, often leading to the database stopping growth, epoch sync not catching up, and the node restarting the sync process.
2.  **Specific Error Logs:** You might observe errors like "ERROR blocks_delay_tracker", "WARN near_chain::chain: get_new_flat_storage_head could not get last final block", or "ERROR state_snapshot: Failed to move FlatStorage head".
3.  **Resource Limitations:** Insufficient disk I/O, CPU, or memory can also lead to slow or stalled state synchronization.
4.  **Network Instability:** Unstable network connection to peers can disrupt the state sync process.

Solution:
1.  **Upgrade `nearcore`:** Ensure you are running `nearcore` version 2.10.4 or newer. If you are on an older `2.10.x` release, apply the specific commit `ad1934586f506ebdb0be72380c31a560bc1531d9` if a full upgrade isn't immediately possible. This commit significantly improves state sync performance by increasing the number of threads for state sync tasks.
2.  **Monitor Sync Phases:** After initial state download (which can take several hours), the node transitions to downloading blocks. If the sync appears to restart automatically after "State sync done" logs, or if you see repeated errors related to block tracking or flat storage head, it indicates an issue.
3.  **Check Resources:** Ensure your node meets the recommended hardware specifications, especially for disk I/O.
4.  **Review Network:** Verify your network connection to peers is stable.
5.  **Clean Sync (if stuck):** If the node remains stuck in a loop despite upgrading, clearing `~/.near/data` and starting a fresh sync might be necessary.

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

Cause: This issue frequently occurs when the backup node's `config.json` is not set up correctly, or an epoch sync was missed after configuration changes.

Solution: For detailed and up-to-date instructions on setting up a failover node, including `ShadowValidator` configurations and required resync procedures, please refer to the dedicated guide: [How to set up Failover/Backup node](/validator/failover-node-instruction). This guide covers modern failover strategies and prevents common pitfalls.

***My node sends many request and has memory usage spike.***

Cause: This is infrequently observed but sometimes happens. A node starts to send too many requests and causes memory usage spikes, then it is stuck after 10 minutes and runs out of memory.

Solution: Restart the node.

***What are the causes of a node’s corrupt state?***

- Late upgrade due to a different protocol version transition
- Incorrectly stopping the node. The node needs to write the latest updates to disk to keep DB in a consistent state.
- Bad snapshots: Please raise the issue on [Zendesk](https://near-node.zendesk.com/hc/en-us/requests/new) to alert us.
- DB migration known issue: If you stop the DB migration, the node will end up in a corrupt state.

***My node shows inconsistent DB State or DB Not Found.***

Cause: Inconsistent DB state, DB not found are usually related to corrupt state (see above).

Solution: Depending on the severity of issue, the node can be restarted to solve for an inconsistent state. If more severe, the node may have to download the latest snapshot and restart.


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

### Troubleshooting Node Crashes After an Upgrade

**Scenario:** Your producer node crashed after a binary version upgrade and restart.

**Initial Steps:**

1.  **Collect Logs:** As demonstrated in the conversation, collecting logs is crucial. Gather:

    *   Logs from the initial state sync (if applicable).

*   Logs from the period when the node was validating properly.

*   Logs specifically from the fatal restart event and immediately preceding the crash.
2.  **Review Logs for Keywords:** Look for terms like "panic", "fatal", "error", "corrupt state", "DB error", "out of memory", "incompatible", or specific version mismatch warnings.
3.  **Check Version Compatibility:** Ensure the new binary version is fully compatible with your current chain state and protocol version. Refer to release notes for specific requirements.
4.  **Disk Space:** Verify sufficient disk space. An upgrade might require temporary additional space for migration or new data structures.
5.  **Corrupt State:** If logs indicate a corrupt database state, refer to the "My node shows inconsistent DB State or DB Not Found" section for solutions, which often involves downloading a recent snapshot and re-syncing.
6.  **Temporary Rollback (if safe and possible):** If the upgrade immediately led to a crash and no significant state changes have occurred on the network that would prevent it, consider temporarily reverting to the previous working binary version to stabilize the node while you investigate the logs further. This should only be done with extreme caution and understanding of potential network impact.
7.  **Resource Exhaustion:** Check for spikes in CPU, memory, or disk I/O around the crash time. Insufficient resources for the new binary could be a cause.

**Solution (General):**
*   **Restart:** Often, a simple restart can resolve transient issues.

*   **Epoch Sync Recovery:** If the DB is corrupt, re-sync your node.

*   **Seek Community / Support:** If you're unable to diagnose or resolve the issue, follow the guidance in the "Still seeing an issue with your node?" section to submit a bug report with your collected logs.

## Still seeing an issue with your node?
Please find a Bug Report on Zendesk, https://near-node.zendesk.com/hc/en-us/requests/new, to the NEAR team, and attach your logs.
