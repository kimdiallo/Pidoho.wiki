## Preparation

### First of all, you need the following equipment: 
---

* a Raspberry Pi

* a power supply 

* a microSD card with matching adapter

* an internet connection 

* an other computer Mac, PC ore Linux driven Computer 
	
<br/>


### Initial setup
---

[Download](https://github.com/hypriot/image-builder-rpi/releases/download/v1.9.0/hypriotos-rpi-v1.9.0.img.zip) the latest image of [HypriotOS](https://blog.hypriot.com/)

###### Other distributions on the Pi with current docker may also do it, but I highly recommend HypriotOS and expose all the rest of this manual to it.

The image have to be written on a microSD card. How that works depends on the operating system you use.

<details>
<summary>
macOS / Linux 
</summary>
<p>

1. Open a terminal. On Linux systems with GUI you can do it with `ctrl+alt+t` and for macOS just type `terminal`in spotlight or read [this](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) for further information.

2. Enter the directory where the previously downloaded image is located. Most widely used and therefore our example is `Downloads`.

```bash
cd Downloads 
```

3. Unpack the downloaded file.

```bash
unzip hypriotos-rpi-v1.9.0.img.zip 
```

4. Insert and locate the microSD card. 

<details>
<summary>
on macOS  
</summary>
<p>

 * Get information about the available disks without the microSD.
```bash 
diskutil list
```

 * Insert the microSD card.

 * Run `diskutil list` once again and see which disk has appeared, this is your microSD. Notice the location of it, for disk3 this would have to be `/dev/disk3` for example. <br/> :warning: Please be really sure that you have identified the correct disk! Accidentally overwrite the wrong disk can be very annoying. :warning:

 * Unmount the disk.
```bash 
diskutil unmountDisk /dev/DISK
```
:point_up: Replace `DISK` with the previously determined one.

<br/>

</details>

<details>
<summary>
Linux 
</summary>
<p>

 * Get information about the available disks without the microSD.
```bash 
lsblk
```

 * Insert the microSD card.

 * Run `lsblk` once again and see which disk has appeared, this is your microSD. Notice the location of it. This will be something like `/dev/mmcblk2` or `/dev/sd1` for example. <br/> :warning: Please be really sure that you have identified the correct disk! Accidentally overwrite the wrong disk can be very annoying. :warning:

 * If a partition from the microSD is already mounted, unmount them.
```bash 
unmount /dev/DISK
```
:point_up: Replace `DISK` with the previously determined one.

<br/>

</details>

<br/>

5. Copying the image to the microSD.
```bash 
sudo dd bs=1M if=hypriotos-rpi-v1.9.0.img of=/dev/DISK
```
:point_up: You have to replace `DISK` again, enter your password and then be patient, this step takes a bit longer.

6. Eject the microSD and put it in the Raspberry Pi.

7. Connect the Raspberry Pi to your router and the power adapter. Wait 2 minutes.

8. Establish a SSH connection to your Raspberry Pi. The default password is "hypriot"
```bash
ssh pirate@black-pearl.local
```



</details>

<br/>

<details>
<summary>
Windows 
</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</details>
