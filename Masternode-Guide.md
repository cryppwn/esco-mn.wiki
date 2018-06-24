This guide will walk through installation of an Escrow Masternode on a new VPS. The masternodes will run as a Docker container on your VPS. Each container requires about 256MB of memory and enough disk space to store the blockchain data. 

## Docker Install
On the VPS that will be running your Masternodes run the following command to install the latest release of Docker.
```
curl -fsSL get.docker.com | sh
```

On Ubuntu 18.04 VPS's you may need to run the following command until Docker publishes a stable version compatible with Ubuntu 18.04. Try the first command first either way. 
```
curl -fsSL test.docker.com | sh
```

## Windows Control Wallet Setup
You'll need to do a few things on your Windows control wallet to get started. 

### Create Masternode Private Keys
1. On the Windows wallet, open **Help -> Debug Window -> Console** and type in
   ```
   masternode genkey
   ```
   Copy this down for later use and close the Console.
1. Go to the **Receive** tab and create a new address where you will send the 1500 ESCO payment for the MN

   ![Masternode Address](https://i.imgur.com/XWParHF.png)

   Right click on the new address and press **Copy Address**
1. Go to **Send** tab and paste the Address into the **Pay To** field. The **Label** field will automatically populate. Send exactly 1500 ESCO to this address.
   **Note:** If you are running other masternodes through this wallet, make sure to enable Coin Control Features and specify inputs that are not already being used in another MN. 
1. Go to the transactions tab and wait for 10 confirmations on your sent payment.
1. **Help -> Debug Window -> Console** and type
   ```
   masternode outputs
   ```
   Copy the output and index, you'll need this later.  

### Modify Escrow.conf
1. Open the Windows File Explorer and paste this into the address bar `%appdata%/Escrow/`
1. Open `Escrow.conf`. It should ask you how you want to open this file, just use Notepad or any text editor.
1. Update the file to look more like this:
   ```
   rpcuser=SomeUserName
   rpcpassword=SomeExtraLongPasswordWithNoSpecialCharacters
   rpcallowip=127.0.0.1
   listen=1
   server=1
   daemon=1
   staking=1
   logtimestamps=1
   ```
1. Restart the Escrow Wallet


## VPS Setup
The Docker container deployment has been scripted. You will need the RPC user id and password you created above as well a the masternode private key generated from the `masternode genkey` command and the VPS IP address. 

1. Run the `create_masternode` script
   ```
   bash <(curl -s https://raw.githubusercontent.com/cryppwn/esco-mn/master/create_masternode.sh)
   ```
1. Enter the values as needed, or press enter to use the defaults.

   ![create masternode script](https://imgur.com/Oh1KMMo.png)

Once the script completes a new directory will be created under `~/esco/<mn-name-entered>`. If any values need to be modified in the `Escrow.conf` file, it can be found in this directory. 

To view the status of the deployed Docker container masternode use these docker commands. 

```
docker exec -it <mn-name-entered> ./Escrowd getmininginfo
docker exec -it <mn-name-entered> ./Escrowd masternode status
docker exec -it <mn-name-entered> ./Escrowd masternode debug
docker logs --tail 500 <mn-name-entered>
```

When the masternode has completed syncing you can now start the masternode from the Windows wallet. 

You can check the sync status by running the above `getmininginfo` command. When the `blocks` value is stable and only increases once every minute or so, your masternode is synced. 

## Creating & Starting the MN from the Windows Wallet
All that's left is creating the MN from the Windows Escrow Wallet UI.

1. Unlock wallet from **Settings -> Unlock Wallet** uncheck the "for staking only" box
1. Go to the **Masternodes** tab and over to **My Masternodes** then click **Create**.
1. Fill in the details based on the values you copied earlier

   ![masternode create](https://imgur.com/Hv1rVfG.png)
1. Press **Update** and **Start**

At this point you should see Masternode started successfully and Masternode is Running in the My Masternodes list. If not, look at some of the docker commands to debug the status of your masternode. 