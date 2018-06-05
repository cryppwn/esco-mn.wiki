**NOTE** This doc needs updating, for now just use the `create_masternode.sh` script for each new MN... it'll just take a little while longer to download the full ESCO blockchain.

When running multiple Masternodes on one VPS, you can bootstrap the new masternodes configuration by copying over the existing MN data directory. 

If you ran the `create_masternode.sh` script, all you'll need to do is copy the existing masternode folder over to a new name.

```
cp -R ~/esco/<existing-mn-name> ~/esco/<new-name>
```

Then run the `create_masternode.sh script and fill in the values to launch another docker container for the new masternode. 