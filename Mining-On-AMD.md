# Mining with AMD cards

Mining ERA is fun, rewarding, and easy. This guide will help you get started mining on AMD cards.

## Mining on Windows

1. Download SGminer with HMQ1725 algo support [from here](http://cryptomining-blog.com/tag/sgminer-hmq1725/)
2. Extract the files to a folder on your desktop.
![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/sgminer-folder.png)
3. Choose one .bat file, right click it and hit edit.
4. Within one of the .bat files you can delete everything there and replace with the code provided below.

`setx GPU_FORCE_64BIT_PTR 0`

`setx GPU_MAX_HEAP_SIZE 100`

`setx GPU_USE_SYNC_OBJECTS 1`

`setx GPU_MAX_ALLOC_PERCENT 100`

`sgminer.exe –no-submit-stale –kernel hmq1725 -o <Pool_Web_Address> -u YOUR_ERA _WALLET_ADDRESS -p c=ERA -I 18`

![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/sgminer-bat-file.png)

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