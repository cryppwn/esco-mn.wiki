This guide will walk through installation of an Escrow Masternode on a new VPS. The masternodes will run as a Docker container on your VPS. Each container requires about 256MB of memory and enough disk space to store the blockchain data. 

## Docker Install
On the VPS that will be running your Masternodes run the following command to install the latest release of Docker.
```
curl -fsSL get.docker.com | sh` 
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

### Modify Escrow.conf
1. Open the File Explorer and enable [visibility for Hidden Folders](http://bfy.tw/IS8T)
1. Navigate to the [Escrow.conf](file:///%appdata%/Escrow/Escrow.conf)


### Scripted MN Setup
Run the `create_masternode.sh` setup script.
```
source <(curl -s https://raw.githubusercontent.com/cryppwn/esco-mn/master/create_masternode.sh)
```
