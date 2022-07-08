* Download the latest Alpine-Virt iso
* Create a new VM and attach the ISO
* Power on the VM, booting from the ISO
* Open the console and sign in as root (there should be no password)
* Run the command 'setup-alpine' and use the following parameters:

 ** Enable DHCP

 ** Set hostname to flek3s

 ** Install to sda as sys

* Reboot the VM and detach the ISO 
* Sign in as root
* edit /etc/apk/repositories and uncomment the community line
* Update the repo cache:      apk update
* Add some needed packages:   apk add git bash curl 
* Pull down the latest flek3s code:    git clone https://github.com/shanepliant/flek3s.git
* Change directory into the flek3s project directory:   cd flek3s
* Run the overlay script to add the flek3s and third party components to the VM:   bash ./overlay.sh
* Remove the flek3s project folder
* Poweroff the vm 
* Export the image or clone it as desired
