HCXDumpTool and HCXTools Command Cheat Sheet

I am a complete newbie when it comes to Linux and wireless "hacking", so perhaps this guide is of some use to people, it is from start to finish, a very basic way to get things started.
 
I use the **Alfa AWUS036NH with Kali**, works out of the box. I am using Ubuntu at present, again, works fine. 

Remember to plug the above in correctly, that sounds dumb, but the cable to device end is actually quite stiff, looks like the device is connected - when in fact it is not - I have seen a few posts about this happening to others as well.

Only major issue I had related to the "inbuilt" Kali/Ubuntu NetworkManager conflicting and causing issues when I start the process  - that is where the Stop networkmanager.service command is useful.
 
Most guides use AirMon-Ng commands to put the device into monitor mode - this is not needed as **Hcxdumptool does this for us.**
 
Installation:
git clone https://github.com/ZerBea/hcxdumptool.git

cd hcxdumptool

sudo apt-get install libcurl4-openssl-dev

sudo apt-get install libssl-dev

sudo make

sudo make install

sudo hcxdumptool -I
 
^If you have onboard wifi **and **an external device, the above command is useful for differentiating between devices, obviously if we are connecting external hardware, we want to use that. 
 
sudo hcxdumptool -i *interface name obtained from the above command* --do_rcascan

This command is telling us what the wifi device can 'see' - Laymans terms

Above can be used for recon of target AP as well, if you are close - if we can narrow the channel to scan on, perhaps it is a more efficient way to target an AP

Ctrl+C to quit
 
If you receive a warning like this:

warning: NetworkManager is running with pid *Number*
warning: wpa_supplicant is running with pid **Number**
 
Use this command to stop the in-built OS network manager from interfering with the process:
 
sudo systemctl stop NetworkManager.service
sudo systemctl stop wpa_supplicant.service
sudo hcxdumptool -i *interface name* --check_driver
If everything is in order you will see a statement regarding system calls, and everything being in order. 
 
rerun:

sudo hcxdumptool -i *interface name* --do_rcascan
 
Sudo hcxdumptool -i *interface name* -o test.pcapng --enable_status=1

This command will run the tool^ - and save the file as “test.pcapng”

You can target specific channels only using -c command after -i (you can figure that out from the do_rcascan)

Scan for as long as you think is required (I am still figuring out this step)

 
Separate process but needed after you have conducted the above:

git clone https://github.com/ZerBea/hcxtools.git

cd hcxtools
 
sudo make
sudo make install 
 
Sudo hcxpcapngtool -o “filename you want, to load into Hashcat” “location of .pcapng from the Hcxdumptool process” 

This will create a file we can use to load into Hashcat. 
 
Useful:
https://github.com/ZerBea/hcxtools/issues/150

I haven't needed this but it can be used to set the device to monitor mode.
Monitor Mode can be set with these commands:
sudo ip link set *blah* down
sudo iw dev *blah* set type monitor
sudo ip link set *blah* up
sudo iw dev *blah* info

Things You Want To See Hcxdumptool Process 

PMKIDROGUE:
the PMKID is requested by hcxdumptool and not by a CLIENT. You can recover the password from both of them.
 
M1M2ROGUE :
EAPOL M2 is requested from a CLIENT by hcxdumptool and not from an ACCESS POINT. You can recover a valid password from it.
 
PMKID: a5c839f2b94e044a32d61759c83f2930 KDV:2
You captured a PMKID requested from a CLIENT. WPA version (Key Descriptor Version) is WPA 2.
 