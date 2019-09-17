The following commands are step by step instructions for Tomo masternode operators that can be used for two major use-cases:
1. **Fixing nodes that are stuck**; evidenced by a node that stays on a block and doesn't progress
2. **Jumpstarting a newly setup masternode**; avoid waiting a week for synchronization

Basically, you download a compressed version of the last-known "good" chaindata. This comes from Tomochain Ptd on a weekly basis. You remove the nodes old data and update it with the newly downloaded data. Finally you restart the sync-process from this known-good checkpoint.

Note: Assure that you have enough disk space for both the tar file AND its uncompressed contents. Double the space or more.

```shell
# Login as user that has access to tmn or docker-compose
# Download Tomo's chaindata archive (make sure you have enough disk space available)
TAR_FILE="20190813.tar"; wget https://chaindata.tomochain.com/$TAR_FILE -P /tmp

# Stop your node (for tmn users)
tmn stop
# OR in the node folder (for docker-compose users)
docker-compose stop

# Store the name of your volume (no response will show when command is run)
VOLUME_NAME=$(docker volume ls -q)

# Remove your nodes old data (for tmn users)
sudo rm -rf /var/lib/docker/volumes/$VOLUME_NAME/_data/data/tomo/chaindata
# OR (for docker-compose users)
sudo rm -rf /var/lib/docker/volumes/$VOLUME_NAME/_data/tomo/chaindata

# Extract the data (for tmn users)
sudo tar xvC /var/lib/docker/volumes/$VOLUME_NAME/_data/data/tomo/ -f /tmp/$TAR_FILE
# OR (for docker-compose users)
sudo tar xvC /var/lib/docker/volumes/$VOLUME_NAME/_data/tomo/ -f /tmp/$TAR_FILE

#####
# Tip: extract the data in background
# In case you can not wait for the extraction finish, you can run it in the background
nohup tar xvC /var/lib/docker/volumes/$VOLUME_NAME/_data/data/tomo/ -f $TAR_FILE &
#####

# Start your node back (for tmn users)
tmn start
# OR in the node folder (for docker-compose users)
docker-compose start

# If you're really running out of space, remove the tar file
# keeping it might be a good idea if you get stuck further before a new snapshot is released
rm /tmp/$TAR_FILE
```