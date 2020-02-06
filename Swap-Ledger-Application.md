## Introduction
Swap is a community developed cryptocurrency striving for robust privacy, ecosystem fairness, full transparency, secure blockchain, and ease of use.

Swap recommends the use of a Ledger device as it helps to keep your private key save and secure through all transactions and your private key does not leave the device at all times, even when used on an infected computer.

This guide takes you through the steps to get Swap wallet and Ledger support for Swap. You will need to download and install the Swap GUI Wallet and Ledger Live for this.

## Requirements
* You have initialized your Ledger Nano S
* The latest firmware is installed
* Ledger Live is ready to use
* Swap GUI Wallet is installed

## Software Dependencies
This guide can be used for both Windows and Linux. Both system requires Python and the ledgerblue module to be installed. This section will be removed when the application is listed on Ledger Live.

Install Python
1. Visit the [Python release page](https://www.python.org/downloads/release/python-381/) and install Python for Windows. For linux, using `apt install python3 python3-pip` is enough.
2. Open up a Powershell prompt for windows or a Terminal for Linux.
3. Install the ledgerblue module by entering this command for windows `pip install ledgerblue` or this command for Linux `pip3 install ledgerblue`.
4. Follow the guide by copying and pasting the sideload command. For Linux, replace python with python3 as python refers to version 2.7 which is unsupported.

## Install XWP app on Ledger Nano S
1. Open the Manager in Ledger Live.
2. Connect and unlock your Ledger Nano S.
3. If asked, allow the manager on your device by pressing the right button.
4. Find Swap in the app catalog.
5. Click the Install button of the app.
6. An installation window appears.
7. Your device will display Processing…
8. The app installation is confirmed.

## Use Ledger Nano S with GUI Wallet
1. Connect your Ledger device to your computer and select the Swap app.

2. Open the Swap GUI Wallet

2a. If this is the first time opening the wallet, create your wallet by selecting the hardware option. Leave all other information blank. Your Ledger device will ask you to confirm the export of your view key at this point.

2b. Select a suitable password for your wallet. You will need this password along with your ledger to unlock your wallet.

2c. Select your choice of a local daemon or a remote daemon for the initial sync.

A list of known remote nodes are listed below for your convenience.
```
node.swap.fyi:19950
58.185.155.109:19950 (Special thanks to Reeyon, Asia node)
Node.bitkitten.xyz:18850 (Special thanks to Rixxter, EU node)
node.pocketwhale.info:19950 (Special thanks to Leafy, high performance North American node)
```

2d. Allow the wallet to sync with the daemon before resuming the rest of the guide.

3. If you have already created your wallet, enter your password to unlock your wallet.

4. Under Settings > Node, select your choice of a local node or remote node.

5. After entering your password, your Ledger device will ask you to confirm the export of your view key. Approve the export and you will be able to see your balance on the dashboard.

## Sending XWP with Ledger Nano S
When logged in with Ledger, sending XWP is easy. After filling in the necessary information, the wallet will display a window while it creates the transaction. Meanwhile, keep an eye on your Ledger Nano S as it will ask you to accept or reject the fee and the transaction.

## Final Notes
For additional help, you may reach out to Swap developers and community through the links below.

Reddit: https://www.reddit.com/r/SwapProject

Discord: https://discord.gg/egc4md9

Telegram: https://t.me/swapxwp

You may report issues with the ledger and/or the GUI wallet at the below links.

Ledger App: https://github.com/swap-dev/ledger-app-swap/issues

GUI Wallet: https://github.com/swap-dev/swap-gui/issues

## Acknowledgements
This guide was written by Ryan “Cryptoxic” with inputs from RainbowMiner and the swap dev team. I would like to thank the Dev team for putting their time and effort into making Swap, without them, this user guide would not exist.