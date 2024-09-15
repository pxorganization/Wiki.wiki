## KCLI στον Server μας

**KCLI**

`sudo pip3 install bpytop`

bpytop


**Download rep:**

`curl -s https://raw.githubusercontent.com/karmab/kcli/main/install.sh | bash`

**Install rep:**

`sudo apt install -y qemu-kvm virt-manager libvirt-daemon-system virtinst libvirt-clients bridge-utils`

**Enable and Start:**

`sudo systemctl enable --now libvirtd`

`sudo systemctl start libvirtd`

**Status:**

`sudo systemctl status libvirtd`

**Δικαιώματα χρήστη ?? Θέλει μελέτη (Δεν δουλεύει)**

`sudo usermod -aG kvm $USER`

`sudo usermod -aG libvirt $USER`

**Create a Ubuntu VM**

> Download an Ubuntu 22.04 Image:

`---kcli download image ubuntu2204`

> This command downloads an Ubuntu 22.04 image that can be used for creating virtual machines.

**Create a Virtual Machine:**

`----kcli create vm -i ubuntu2204 myvm`

> This command creates a virtual machine named 'myvm' using the Ubuntu 22.04 image.

**List Virtual Machines:**

`-----kcli list vm`

> Lists the virtual machines.

**SSH into the Virtual Machine:**

`----kcli ssh myvm`

> This command allows you to SSH into the 'myvm' virtual machine.

**DELETE vm**

`sudo kcli delete vm myvm -y`

**View images list**

`sudo kcli list images`

**View network vm list**

`sudo kcli list networks`