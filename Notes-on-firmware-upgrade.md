To upgrade the firmware on compatible DRGcCBP device, you need [nRF Connect for Mobile](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile). 

The mobile app is available via [AppStore](https://itunes.apple.com/us/app/nrf-connect/id1054362403) or [Google Play](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp).


# Detailed steps

* Enter DFU (device firmware upgrade) mode     
  1. Power off the board
> ![poweroff](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/poweroff.jpg)
  2. Hold down the tactile button while powered-off
> ![poweroff](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/click.jpg)
  3. Power on without releasing the tactile button
> ![poweroff](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/poweron.jpg)
  4. Device ready to DFU. Expected behavior: **NO** LED lights up

* Obtain firmware.zip (contact author) file and upload it to a location (e.g. Google Drive) accessible to nRF Connect

* Upload firmware.zip to the board
  1. Seach for DRG_BOOT in nRFConnect
> ![search](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFSearchDRGBoot.png)
  2. Connect to DRG_BOOT 
  3. Select DFU upload via the circular icon next to "DISCONNECT"
> ![connect](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFConnectDRGBoot.png)
  4. Select file type: Distribution packet (ZIP)
> ![selectZIP](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFSelectZip.png)
  5. Browse and select the firmware packet
> ![selectDFU](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFSelect.png)
  6. Wait for upload
> ![nRFDFUStart](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFDFUStart.png)
> ![nRFUpload](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFUpload.png)

* Verify DRGcBP starts up
> ![nRFDRGcBP](https://github.com/taoyilee/bp_demo/blob/add_docs/docs/img/nRFDRGcBP.png)
