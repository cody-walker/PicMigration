<h1>Mac Photo Library Migration</h1>

<h2>Description</h2>
The client wants to backup photos from their device to an external/backup disk. Upon investigating the client’s current process, it was uncovered they were attempting to copy/paste the existing photos to a new folder on the startup disk which caused the machine to stall due to having limited local disk space.
<br />


<h2>Languages and Utilities Used</h2>

- <b>Disk Utility</b> 
- <b>External/Backup Disk</b>

<h2>Environments Used </h2>

- <b>MacOS Sierra </b>(version 10.12.6)

<h2>Program walk-through:</h2>

First, we will reformat the external disk to be compatible with the device.

  1. Connect the external disk.
  2. Open the Disk Utility app on the Mac by double-clicking Disk Utility in the /Applications/Utilities folder.
  3. Choose View > Show All Devices.
  4. In the sidebar, select the storage device you want to erase, then click the Erase button.
  5. Click the Format pop-up menu, then choose a file system format.
  6. Enter a name.
  7. (Optional) If available, click Security Options, use the slider to choose how many times to write over the erased data, then click OK. Secure erase options are available only for some types of storage devices. If the Security Options button is not available, Disk Utility cannot perform a secure erase on the storage device.
  8. Click Erase, then click Done. <br/>

 ![Screenshot 2024-03-22 181308](https://github.com/cody-walker/PicMigration/assets/148695140/124c3d4a-cb7b-4dc2-8a43-2d80b8203884)
<br />
<br />

Next, we will transfer a copy of the client's photos from Photos Library to the external/backup disk. <br/>
1. Quit Photos.
2. In the Finder, open the folder that contains Photos Library. By default, Photos Library is stored in the Pictures folder of your home folder. You can open your home folder by choosing Go > Home from the Finder menu bar.
3. Drag Photos Library to a location on your external storage device.
4. After the move is finished, double-click Photos Library in its new location to open it.



 <br />
<br />
</p>
