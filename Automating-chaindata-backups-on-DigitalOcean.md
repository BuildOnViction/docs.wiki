# WIP

When a node need to restore its chaindata if a fork happened or if it's stuck at checkpoint for example, the fastest solution would be to have a backup to restore it as quickly as possible.

We'll see here how to automate that on DigitalOcean.

This howto assume the following:
- You are running your node on DigitalOcean
- Your masternode data is stored on as DigitalOcean volume
If not, you will have to adapt it to your provider.

## intro
The easiest way to backup your chaindata on DO would be to take a snapshot of the volume containing it.
Snapshots on DO are made in a matter of seconds. Also a volume can be created based on a snapshot on the same timelapse.

A snapshot cost $0.05$ per month per GB.

Unfortunately, DO only propose to automate **weekly** snapshot of a **droplet**. 

What we want is automating **daily** snapshots of a **volume**.

## goutte
One solution is to use the tool we created for this purpose: [tomochain/goutte](https://github.com/tomochain/goutte)

There is also other tools like https://snapshooter.io but ours have the benefit of being free as in freedom and free as in free beer.

We'll automate it trough the free plan of travis CI via github.
For more option, take a look at the readme.

### what you'll need

- [A GitHub account](https://github.com/join)
- [Signup with your GitHub account on Travis CI](https://travis-ci.com/signin)
- [A DigitalOcean personal access token](https://www.digitalocean.com/docs/api/create-personal-access-token/)

### backup repo

To start with we need to create a repository that will contain the configuration for your backups.

The easiest way would be to fork tomochain's [backup repo](https://github.com/tomochain/backups) which already contain all the files to make it work with travis.
Simply click on the "Fork" button on the top left. 

Once done, edit the file "goutte.toml" in your repo.

Change the retention to your desire and change the volume list to your volume name. For example:
```toml
retention = 2

[volumes]
names = [
  'my-masternode-chaindata-volume-name',
]
```

## Run the backup with travis

Go on the [repositories management page](https://travis-ci.org/account/repositories) of Travis. Click "Sync account"