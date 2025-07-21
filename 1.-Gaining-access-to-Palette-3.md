# Gaining access to Palette 3
We will be going over the steps you will need to take in order to gain access to the Palette 3. Making modifications will involve a bit of risk. Do this at your own expense; I won't be responsible if things go wrong with accessing the Palette 3.

To allow access to Palette 3, we will be modifying the SSH keys allowed on the Palette 3. SSH is the only way we can interface with the Palette 3 remotely, unless you want to plug in a keyboard and utilize the terminal screen. After adding the SSH key, we can then modify the password that comes with the Palette 3 as well as connect it to Klipper later on.

At the time, we know that the default username is `mosaic`. However, we do not know the password so this is the only way to externally gain access to the Palette 3.

# SSH to Palette 3
Requirements:
 - System that can read EXT4 file systems. This can be a Raspberry Pi or a Linux system.
   - This system must be able to run the `rpiboot` utility, which is necessary for gaining access to the filesystem.
   - For Windows users, it highly recommended to use a linux live boot usb instead to make this process easier (any distro should be fine). However, generate the SSH key on Windows first and add that public key instead of generating it on the live boot usb.
 - A USB B cable (typically used for regular 2d printers)
 - SSH keys initialized on the system capable of reading EXT4

## Step 0: Preparations
To make this process easier, we will pre-generate the SSH keys beforehand. If you have not generated this yet, use `ssh-keygen` to create your SSH key. I would recommend following a guide to generate this as it is crucial to getting the Palette 3 to work. After you generate it, open the public key that was generated (~/.ssh/id_*.pub) and keep the contents for later. This will be added to the Palette 3.

## Step 1: Boot Palette 3's CM3 into bootloader mode
I will copy paste the first step to enable bootloader mode from [Mosaic's website](https://support.mosaicmfg.com/Guide/Installing+the+OS+on+the+Compute+Module/191?lang=en):

1. Ensure the power is unplugged before starting this process
2. Remove the screen cover
3. Undo the thumbscrew holding the splice core in place. Lift the Splice Core out of your Palette.
4. Unplug your unit, hold the button located under the Splice Core, while plugging your unit back in.
5. Hold the button for an additional 10 seconds and then release.

After this process, your screen should be on but have nothing displayed on it.

## Step 2: Run `rpiboot` bootloader program
So far, the CM3 has not fully booted yet. To complete the boot process, we need to run `rpiboot`. Follow the instructions below to install rpiboot on your system:
https://www.raspberrypi.com/documentation/computers/compute-module.html

After you install it, use the USB B cable to plug the Palette 3 into your system of choice. The USB A cable should be connected to your PC and the USB B should be connected to the USB B port on the Palette 3. You can then run `rpiboot` (either in terminal or with the Windows provided application). `rpiboot` should detect that your Palette 3 is connected. When it finishes, the filesystem on the CM3 should be made open to you for modification. On Linux, you will see `rootfs` and `boot`. On Windows, you will need another utility to read EXT4 filesystems (this is why live usb is better).

Mount `rootfs` and you should see the files contained on the Palette 3.

## Step 3: Add public SSH key to Palette 3
In the `rootfs` mount, navigate to `/home/mosaic`. If there is no `.ssh` folder, create it and enter it. Inside the folder, create another file called `authorized_keys` (no file extension). Inside this file, paste your public SSH key you made from step 0.

Once you finished this, UNMOUNT the `rootfs` drive first, and then disconnect the Palette 3 from the system. Now when it reboots, you should be able to access it through SSH. Login with the following command:

```bash
ssh mosaic@<ip-address of Palette 3>
```

Feel free to change the password of the Palette 3 after login and update packages; it is very out of date and is just a Raspberry CM3.