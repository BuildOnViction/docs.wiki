The following are step by step instructions that can be used for two major use-cases:
* Fixing nodes that are _stuck_ at epoch checkpoints; evidenced by a node that stays on a block and doesn't progress
* Jumpstarting a newly setup masternode; avoid waiting a week for synchronization

Basically, you download a compressed version of the last-known "good" chaindata. This comes from Tomochain Ptd on a weekly basis. You remove the nodes old data and update it with the newly downloaded data. Finally you restart the sync-process from this known-good checkpoint.

```shell
# Download our chaindata archive (make sure you have enough disk space available)
wget https://chaindata.sgp1.cdn.digitaloceanspaces.com/2019-01-17.tar -P /tmp

# Stop your node
tmn stop

# Remove your node old data
sudo rm -rf /var/lib/docker/volumes/[YOUR_NODE_NAME]_chaindata/_data/data/tomo/chaindata

# Extract the data
cd /tmp
sudo tar xvC /var/lib/docker/volumes/[YOUR_NODE_NAME]_chaindata/_data/data/tomo/ -f 2019-01-17.tar

# Start your node back
tmn start

# If you're really running out of space, remove the tar file
# keeping it might be a good idea if you get stuck further before a new snapshot is released
rm /tmp/2019-01-17.tar
```