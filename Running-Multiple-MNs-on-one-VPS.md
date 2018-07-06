Using the docker container approach, you can run multiple masternodes on the same VPS. 

## Requirements
- 256MB free RAM per new container or [add swap space](Adding-Swap)
- Use the same `rpcuser` and `rpcpassword` as all other masternodes controlled by the same local wallet
- Use different ports for each masternode container 
- Enough disk space for another copy of the blockchain (about 500MB per MN container at this time, to be safe 2GB per container)

If you used the default ports 7001 and 8001 for your first masternode container, use ports 7002 and 8002 for your second container and so on. 

## Create another MN container (from scratch - safer)
Just run the `create_masternode.sh` script again and ensure the requirements above are met. 

## Bootstrap another MN container
When running multiple Masternodes on one VPS, you can bootstrap the new masternodes configuration by copying over the existing MN data directory. 

If you ran the `create_masternode.sh` script, all you'll need to do is copy the existing masternode folder over to a new name.

```
cp -R ~/esco/<existing-mn-name> ~/esco/<new-name>
```

Then run the `create_masternode.sh` script and fill in the values to launch another docker container for the new masternode. Ensure you name the new masternode the same value as you set above for `<new-name>`.
