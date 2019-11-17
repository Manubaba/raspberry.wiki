Welcome to the raspberry wiki!

# Installation et mise en marche de la carte Raspberry

## Carte Raspberry: orangePI+ 2

![](https://www.armbian.com/wp-content/uploads/2018/02/orangepiplus2.png)

## Choix du systeme linux

Armbian:https://www.armbian.com/

Armbian pour orangePI+ 2 : https://www.armbian.com/orange-pi-plus-2/


## Installation du système armbian

**Pages d'aide:** 

* https://www.linux.org/threads/orange-pi-plus-2e-os-installation.4566/
* http://piboards.com/2017/01/04/easy-set-up-orange-pi/
* Orange Pi plus quick start : http://www.orangepi.org/quickstart/start_1bb17c8e6b10168e6b38dc7c5cee0f.html
* Orange Pi Plus  User Manual  <Version: V0.9 >: http://www.esys.ir/images/img_Item/836/Files/OrangePi_Plus_user_manual_v0.9.pdfnmcli -a d wifi connect


### Téléchargement du système

Archive téléchargée: https://dl.armbian.com/orangepiplus/Ubuntu_xenial_default_desktop.7z

(Console: https://dl.armbian.com/orangepiplus/Debian_buster_next.7z)

win32diskimager/ depuis https://sourceforge.net/projects/win32diskimager/?source=typ_redirect

![](https://user-images.githubusercontent.com/57635403/68611033-782e9100-04b9-11ea-94aa-29d0e812b68c.png)


Lecture de l'image et écriture dans la carte SD (formatée avant) => message "ecriture réussie"

Image chargée dans win32diskimager: Armbian_5.91_Orangepiplus_Debian_buster_next_4.19.59

![](https://user-images.githubusercontent.com/57635403/68611451-6c8f9a00-04ba-11ea-896c-31e4545c77f6.png)

Mettre la carte SD dans la carte orangePI. La brancher ...et l'installation s'est faite en 2 minutes

## premieres commande de configuration

login: root, mot magique: 1234 -> changement: p...4
Nouveau compte p...r, p...4

Obtention du wifi:
nmtui-connect 

Changer l'adresse du serveur apt.armbian.com dans _/etc/apt/sources.list.d/armbian.list_
http://apt.armbian.com -> **https://apt.armbian.com**  

Mise à jour globale:
apt-get update
apt-get upgrade


Installation clavier français: 
dpkg-reconfigure keyboard-configuration

puis su reboot !




## Cloture

sudo halt　

ou 

sudo shutdown –h now

            avoir la capacité mémoire de la carte SD:  sudo fs_resize
        avoir le wifi: sudo nmcli -a d wifi connect (nom du réseau et mot de passe)

## Ecran 3.5 inch RPI

https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A)#Driver
https://forum.armbian.com/topic/7119-guide-how-to-configure-tft-display-touchscreen-on-orange-pi-pc-mainline-kernel/
