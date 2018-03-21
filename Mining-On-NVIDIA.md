# Mining with Nvidia cards

Mining ERA is fun, rewarding, and easy. This guide will help you get started mining on Nvidia cards.

## Mining on Windows

1. Download the most recent ccminer release [from here](https://github.com/tpruvot/ccminer/releases)
2. Extract the files to a folder on your desktop.
![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/ccminer-folder.png)
3. Choose one .bat file, right click it and hit edit.
4. Within one of the .bat files you can delete everything there and replace with the code provided below.

`ccminer-x64 -a HMQ1725 -o <Pool_Web_Address> -u YOUR_ERA _WALLET_ADDRESS -p c=ERA`

`pause`

![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/ccminer-bat-file.png)

5. Save and exit, and run the .bat file.

## Mining on mac

- [x] Don't mine on a mac.

## List Of Pools
Here is a list of the currently active ERA pools you can mine to, when selecting a pool, replace the <Pool_Web_Address> from your .bat file with one of the pool addresses listed below.

1. `stratum+tcp://zate.ddns.net:3747` [Link to pool website.](http://zate.ddns.net/)
2. `stratum+tcp://hashfaster.com:3748` [Link to pool website.](https://hashfaster.com/)
3. `stratum+tcp://eu1.protopool.net:3747` [Link to pool website.](https://protopool.net/)
4. `stratum+tcp://gpu-pool.com:3747` [Link to pool website.](https://gpu-pool.com/)

*Note:* The order in which these pools are listed does not represent any form of recommendation as to which is best, while essentially all pools will provide equal payouts it is important you do your own research into which pool you choose to mine on.

## Donations
**__Did this guide help you out? Throw a couple ERA my way:__** EroWkpqM3vZCxFXh2pjJB1PR79Lqqj6wfy