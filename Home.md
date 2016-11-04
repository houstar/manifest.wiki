Welcome to the CoreOS@ppc64le wiki!

* What's CoreOS?
CoreOS is a minimal operating system that supports popular container systems out of the box. The operating system is designed to be operated in clusters. For example, it is engineered to be easy to boot via PXE and on most cloud providers.
* Why we make CoreOS@ppc64le?
Currently, CoreOS only works on amd64 and arm64 platform. So today we're plan to porting CoreOS of ppc64le. And we're encourage your guys join our work~

# Getting started
Let's get set up with an SDK chroot and build a bootable image of CoreOS. The SDK chroot has a full toolchain and isolates the build process from quirks and differences between host OSes. The SDK must be run on an x86-64 Linux machine, the distro should not matter (Ubuntu, Fedora, etc). We're using Ubuntu 16.10 in this example.

# Setup Development
If you're blocked by GFW, please setup tsocks to proxy all you network access.

## setup tsocks
\#sudo apt-get install tsocks
\#ssh -CfNg -D 8168 user@ip_outside_of_GFW
 Configuration tsocks using ssh tunnel.
  1. add contents to /etc/tsocks.conf
    local = 127.0.0.0/255.0.0.0
    server = 127.0.0.1
    server_port = 8168
# Setup git
\#sudo apt-get install git
 #sudo useradd -m -s /bin/bash core
 1. add root permissions to core
 2. git using proxy
    [user]
	name = Leno Hou
        email = lenohou@gmail.com
    [sendemail]
    	smtpserver = /usr/bin/msmtp
    [color]
	ui = auto
    [core]
	editor = vim
        gitproxy = tsocks
    [http]
	proxy = socks5://127.0.0.1:8168
    [https]
	proxy = socks5://127.0.0.1:8168
 
 

