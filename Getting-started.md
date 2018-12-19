## Preparation

### First of all, you need the following equipment: 

* a Raspberry Pi

* a power supply 

* a microSD card with matching adapter

* an internet connection 

* an other computer Mac, PC ore Linux driven Computer 


### Initial setup
---

[Download](https://github.com/hypriot/image-builder-rpi/releases/download/v1.9.0/hypriotos-rpi-v1.9.0.img.zip) the latest image of [HypriotOS](https://blog.hypriot.com/)

###### Other distributions on the Pi with current docker may also do it, but I highly recommend HypriotOS and expose all the rest of this manual to it.

Now the image must be written to the microSD card. How it works depends on the operating system on your computer

<details>
<summary>
macOS / Linux 
</summary>
<p>

1. Open a terminal. On Linux with GUI you can do it with `ctrl+alt+t` and for macOS just type `terminal`in spotlight or read [this](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) for further information.

2. Enter the directory where the previously downloaded image is located. most widely used and therefore our example is `Downloads`.

```bash
cd Downloads 
```

3. Unpack the downloaded file.

```bash
unzip hypriotos-rpi-v1.9.0.img.zip 
```

4. Insert the microSD card. 

5. Locate the microSD card on your System 

<details>
<summary>
on macOS  
</summary>
<p>

 * Get information about all available disks.
```bash 
diskutil list
```

 * Identify the disk of your microSD card. `/dev/disk3` for example. If you are not sure, remove the card and `diskutil list` again, insert the cart and one more run of `diskutil list`. the newly added disk is the microSD card. 

 *  
```bash 
diskutil list
```


</details>

<details>
<summary>
Linux 
</summary>
<p>

```python
print("hello world!")
```

</details>

6.



</details>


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
