Dual boot systems, Linux and Win

Content started due to requirement for dual boot system for NEST neuron simulation tool environment, see [GH](https://github.com/YorkEarwaker/FindingThingsOut/tree/master/nn/snn-sb/nest_intro), .

## Status

Objective
* Dual boot Ubuntu linux on original Win install base .

Activities - Ubuntu linux dual boot
* Uninstall unecessary software, win.
* Delete all unecessary content, win.
* Defrag disk, windows files, 
* Disk Management to free up space, for Ubuntu linux

<todo: consider, move activities with question mark items to todo list until resolved, >
* Don't do SWSP partition on SSD due to unecessary wear?
* Set boot only EFI? 
* CSM compatability turned off?
* Disable Windows BitLocker before installing Ubuntu?
* EXT4 Journalling System? for Ubuntu linux partition file system. Linux cannot be installed on Win NTFS file system.
* ...

TODO
* <todo: research, Ubuntu liveUSB, USB boot?>
* <todo: consider, Mint and other flavours of Ubuntu Linux, >
* <todo: consider, dual boot Ubuntu linux, root partition ~30G more?, home partition ~1G more?, swap partition ~8G more?, >
* <todo: consider, Linux other than Ubuntu, >
* <todo: consider, root partition ~400/500G, one Ubuntu Linux partition >
* <todo: consider, root partition ~200/250G, two separate Linux partitions; first Ubuntu, second TBD >
* <todo: determine; Brave VPN, dual boot Ubuntu linux, licensing, Ubuntu compatible? >
* <todo: determine; UEFI mode in the BIOS is enabled. As this is needed by GPT. >

DONE
* <done: some initial research, iterate until clear this is possible on current hardware, >
* <done: GPT is compatible with disk partition for Ubuntu linux, on Win partition style guid partition table GPT intel ssd disk0, >

## Libraries

WSL Windows Subsystem for Linux 
* Ubuntu WSL, docs [WS](https://documentation.ubuntu.com/wsl/en/latest/), recomended by NEST,
* Ubuntu WSL/WSL2 subreddit, [WS](https://www.reddit.com/r/bashonubuntuonwindows/)
* WSL Basic Commands, docs [WS](https://learn.microsoft.com/en-us/windows/wsl/basic-commands), Microsoft,

Ubuntu, resources
* Ubuntu desktop, help [WS](https://help.ubuntu.com/), Official Ubuntu Documentation, developed and maintained by the Ubuntu Documentation Project
* Ubuntu docs, Canonical, [WS](https://docs.ubuntu.com/), Ubuntu documentation. The docs directory for all Ubuntu operating systems and products.
* Ubuntu wiki, [WS](https://wiki.ubuntu.com), 
* Ubuntu download, [WS](https://ubuntu.com/download), 
* Ubuntu download, desktop, [WS](https://ubuntu.com/download/desktop), blog [WS](https://ubuntu.com/blog/desktop), guide help [WS](https://help.ubuntu.com/stable/ubuntu-help/), 
* Ubuntu, askubuntu, [WS](https://askubuntu.com/), Stackexchange, 
* Ubunut, discord, [WS](https://discourse.ubuntu.com/)
* Ubuntu, forums, [WS](https://ubuntuforums.org/), legacy, replaced by discord, 
* Ubuntu, Chatlist, [WS](https://wiki.ubuntu.com/IRC/ChannelList), Chat, IRC moving to Matrix, Matrix preferred, 
* Ubuntu, Matrix, [WS](https://ubuntu.com/community/communications/matrix/onboarding), getting started with Matrix

Ubuntu, tutorials
* Ubuntu, tutorial, Try Ubuntu before you install it, [WS](https://ubuntu.com/tutorials/try-ubuntu-before-you-install#1-getting-started) liveUSB
* Ubuntu, tutorial, Create a bootable USB stick with Rufus on Windows, [WS](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview) liveUSB
* Ubuntu, tutorial, Install Ubuntu desktop, [WS](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview), Etcher liveUSB for desktop install, 

Ubutnu, help
* Ubuntu, help, UFEI, [WS](https://help.ubuntu.com/community/UEFI), installing Ubuntu on UEFI, 

Tools - liveUSB, bootable USB
* Etcher, [GH](https://github.com/balena-io/etcher/), [WP](https://en.wikipedia.org/wiki/Etcher_(software)), [WS](https://etcher.balena.io/), Recovering broken drives, docs [GH](https://github.com/balena-io/etcher/blob/master/docs/USER-DOCUMENTATION.md?d_id=92e06341-01fc-4a38-a96b-16e28fc39aa8&s_id=1672837261619#recovering-broken-drives) balena, recomended by Ubuntu tutorial, simpler to use
* Rufus, [GH](https://github.com/pbatard/rufus), [WP](https://en.wikipedia.org/wiki/Rufus_(software)), [WS](https://rufus.ie/en/), Reliable USB Formatting Utiliy with Source, Ubuntu tutorial reference, 
* List of tools to create bootable USB, [WP](https://en.wikipedia.org/wiki/List_of_tools_to_create_bootable_USB), 
* List of Linux distributions that run from RAM, [WP](https://en.wikipedia.org/wiki/List_of_Linux_distributions_that_run_from_RAM), 

## Software

Browser
* Brave [WS](https://brave.com/linux/), linux install
* Brave portable [WS](https://github.com/brave/browser-laptop/issues/2953), liveUSB flash drive, not yet available from Brave, 
* Brave protabel apps org [GH](https://github.com/portapps/brave-portable/), not official Brave, <todo: investigate further, likely security issues? >
* Tor browser [WS](https://www.torproject.org/download/), 
* Tor browser portable [WS](https://tb-manual.torproject.org/make-tor-portable/), liveUSB flash drive, <todo: assume same for Brave? >
* 

Orgs
* PortableApps.org, <todo: requires due dilligence, related to liveUSB flash drive issue. >

## References

Terms - dual boot, multi boot
* Multi booting, [WP](https://en.wikipedia.org/wiki/Multi-booting), dual boot
* Boot loader
* Comparison of boot loaders
* Live USB, bootable flash drive, 
* Mulitiboot specification
* Windows Boot Manager

Terms - partitioning
* Disk partitioning, [WP](https://en.wikipedia.org/wiki/Disk_partitioning)
* GUID partition table GPT, [WP](https://en.wikipedia.org/wiki/GUID_Partition_Table), supported by most linux distributions, 
* Partition alignment, [WP](https://en.wikipedia.org/wiki/Partition_alignment)
* Partition table types, [WP](https://en.wikipedia.org/wiki/Logical_Disk_Manager#Partition_table_types)
* Unified Extensible Firmware Interface UEFI, , EFI, modern replacement for BIOS, 

Terms - base, distribution, flavour/spin
* Linux distribution, distro, a distinct linux code repository, one distribution is incompatible with another,
* RHEL fedora, distribution
* Canonical ubuntu, distribution
* Desktop Environment DE, user interface, 
* Runtime identifier RID, .Net [WS](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog)

News Papers

WSL Windows Subsystem for Linux 
* Can Windows 10 have WSL1 & WSL2? [WS](https://superuser.com/questions/1697133/can-windows-10-have-wsl1-wsl2), StackExchange, SuperUser,
* Do I need to reinstall Ubuntu after installing WSL 2?, [WS](https://superuser.com/questions/1582347/do-i-need-to-reinstall-ubuntu-after-installing-wsl-2), StackExchange, SuperUser,
* Does Windows Subsystem for Linux consume resources (CPU/memory/HD) when I don't use it?, [WS](https://superuser.com/questions/1298844/does-windows-subsystem-for-linux-consume-resources-cpu-memory-hd-when-i-dont), 27 February 2018, Stackexchange, Superuser, 

Dual boot, benchmarking, WSL & Ubuntu linux dual boot
* Running a simulation on pure Ubuntu vs on Ubuntu in Windows (WSL), [WS](https://askubuntu.com/questions/1035568/running-a-simulation-on-pure-ubuntu-vs-on-ubuntu-in-windows-wsl), 13 May 2018, Stackexchange, askubuntu,
* Windows 10 WSL vs. Linux Performance For Early 2018, [WS](https://www.phoronix.com/review/wsl-february-2018), 22 February 2018, Michael Larabel, Operating Systems, phoronix
* Dual booting Windows and Ubuntu: is it even worth it with WSL?, [WS](https://dev.to/proman4713/dual-booting-windows-and-ubuntu-is-it-even-worth-it-with-wsl-576o), 30 Aug 2044, short answer yes! #linux, #ubuntu, #bash, #archlinux, 

Dual boot, installing, 
* How do I install Ubuntu alongside a pre-installed Windows with UEFI?[WS](https://askubuntu.com/questions/221835/how-do-i-install-ubuntu-alongside-a-pre-installed-windows-with-uefi), askubuntu, Stackexchange, 
* MOK Message When Booting Linux with Secure Boot Enabled, [WS](https://www.dell.com/support/kbdoc/en-us/000221584/mok-message-when-booting-linux-with-secure-boot-enabled), Dell, 

Dual boot, Mint
* Full install/persistant live-boot on USB for private browsing? [WS](https://forums.linuxmint.com/viewtopic.php?t=320717&sid=695540fe0e896dfd4538ff0a81c24476), 
* Full Install to USB Drive: Four Options, [WS](https://forums.linuxmint.com/viewtopic.php?t=287353), 5 February 2019, Mint, 

Dual boot, partitioning, 
* What Is the Recommended Size for Boot Partition, [WS](https://www.baeldung.com/cs/boot-partition-ideal-size), 6 July 2024, Baeldung,
* Can I have both Windows dynamic disk partition and some other non-Windows partition on the same disk?, [WS](), 31 August 2012, Stackexchange, Superuser 
* <todo: Windows 10 Dynamic Partitioning, check for issues re partitioning for Ubuntu standalone, >
* Can I install Ubuntu in dual boot mode on a disk that has GPT partition style?, [WS](https://askubuntu.com/questions/1315889/can-i-install-ubuntu-in-dual-boot-mode-on-a-disk-that-has-gpt-partition-style), 12 February 2021, aksubuntu, Stackexchange, 

Dual boot, - networking, security, vpn, firewall
* Connect to a VPN, [WS](https://help.ubuntu.com/stable/ubuntu-help/net-vpn-connect.html.en), Networking, Ubuntu,
* Uncomplicated Firewall ufw, [WS](https://wiki.ubuntu.com/UncomplicatedFirewall), wiki, Ubuntu
* UFW & VPN : How to allow reconnection, [WS](https://askubuntu.com/questions/627622/ufw-vpn-how-to-allow-reconnection), 24 May 2015, askubuntu, Stackexchange,
* 

News Papers - Releases, Ubuntu upgrade path, Long Term Suppot LTS, 
* Future LTS upgrade from 22.10 [WS](https://askubuntu.com/questions/1448224/future-lts-upgrade-from-22-10), Ask Ubuntu, StackExchange, 
* BurningIsoHowto, docs [WS](https://help.ubuntu.com/community/BurningIsoHowto), 
* How to upgrade your Ubuntu release, [WS](https://documentation.ubuntu.com/server/how-to/software/upgrade-your-release/index.html), Ubuntu Server, In this page we show how to upgrade an Ubuntu Server or Ubuntu cloud image to the next release
* Releases [WS](https://wiki.ubuntu.com/Releases), wiki, Ubuntu, 
* The Ubuntu lifecycle and release cadence, [WS](https://ubuntu.com/about/release-cycle), Ubuntu, 
* Ubuntu releases, [WS](https://www.releases.ubuntu.com/), com, Ubuntu, These releases of Ubuntu are available

News Papers - Linux distributions, Ubuntu desktop flavours, derivatives, ecosystem
* Ubuntu Flavors, [WS](https://wiki.ubuntu.com/UbuntuFlavors), wiki, ubuntu
* Ubuntu Derivatives [WS](https://wiki.ubuntu.com/DerivativeTeam/Derivatives), wiki, ubuntu
* Understanding the Differences Between Official Ubuntu Flavors, [WS](https://www.reddit.com/r/linux4noobs/comments/ks3ne1/understanding_the_differences_between_official/), linux4noobs, 
* Which Ubuntu distro/flavor would you recommend for modern web dev work + some daily stuff and why?, [WS](https://www.reddit.com/r/webdev/comments/1bu3g6o/which_ubuntu_distroflavor_would_you_recommend_for/), webdev, 
* Why Ubuntu isn't widely adopted?, [WS](https://www.reddit.com/r/linux/comments/1hdp43d/why_ubuntu_isnt_widely_adopted/), linux, 
* What is the difference between a Linux "distribution" and a Linux "flavor", [WS](https://www.reddit.com/r/linux4noobs/comments/kg6int/what_is_the_difference_between_a_linux/), linux4boobs, 
* 12 Best Linux Distros For Programming In 2024, [WS](https://fossbytes.com/best-linux-distros-for-programming-developers/), 25 September 2024, Adarsh Verma, Geek List, FOSSBYTES, 






