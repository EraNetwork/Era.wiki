# Mining with AMD cards

*Warning:* The AMD mining software for this algorithm is stubborn and has been giving users issues getting shares accepted.

Mining ERA is fun, rewarding, and easy. This guide will help you get started mining on AMD cards.

## Mining on Windows

1. Download SGminer with HMQ1725 algo support by [clicking here](http://cryptomining-blog.com/tag/sgminer-hmq1725/)
2. Extract the files to a folder on your desktop.
![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/sgminer-folder.png)
3. Choose one .bat file, right click it and hit edit.
4. Within one of the .bat files you can delete everything there and replace with the code provided below.

`setx GPU_FORCE_64BIT_PTR 0`

`setx GPU_MAX_HEAP_SIZE 100`

`setx GPU_USE_SYNC_OBJECTS 1`

`setx GPU_MAX_ALLOC_PERCENT 100`

`sgminer.exe –no-submit-stale --kernel hmq1725 -o <Pool_Web_Address> -u YOUR_ERA _WALLET_ADDRESS -p c=ERA -I 18`

![](https://github.com/csd113/ERA_Wiki/blob/master/Images/mining/sgminer-bat-file.png)

5. Save and exit, and run the .bat file.

## Mining on mac

- [x] Don't mine on a mac.

## List of mining pools.

[Click here for our most up-to date mining pools list](https://github.com/EraNetwork/Era/wiki/List-of-Mining-Pools)

## Donations
**__Did this guide help you out? Throw a couple ERA my way:__** EroWkpqM3vZCxFXh2pjJB1PR79Lqqj6wfy