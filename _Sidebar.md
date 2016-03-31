# Installation et parametrege de l'image Raspberry

## 1) Récupération de l’image Raspberry:
Pour  télécharger l’image Raspberry : https://www.raspberrypi.org/downloads/raspbian/
 
Pour installer l’image sur le Raspberry, il y a 2 solutions: 
Solution 1 : 
Télécharger Win32DiskImager http://sourceforge.net/projects/win32diskimager/ puis récupérer la dernière image RAW de raspbian sur http://www.raspberrypi.org/ downloads (actuellement la 2013-09-25-wheezy-raspbian.zip) et la décompresser. Puis ouvrir windiskimager et charger l’image de votre OS (xxx.img) puis copier sur la SDcard (Cf figure ci-dessous) Attention, le nom de l’image et le nom du lecteur ne sont pas forcément les bons !
  
Solution 2 : 
Télécharger l’outil de formatage de la carte sd (https://www.sdcard.org/downloads/ formatter_4/eula_windows/) . Insérer la carte sd dans un lecteur, puis la formater. Ensuite télécharger http://downloads.raspberrypi.org/noobs , le décompresser et copier les fichiers décompressés à la racine de la carte. La carte SD est alors prête à être insérée dans la raspberry. Au démarrage, veiller à avoir une connection internet filaire (rj45), puis un menu guide l’installation. On choisira d’installer Raspbian. 

## 2) Configurations dans le bios:
Le clavier sera configuré en qwerty à l’installation, rien de bien embêtant mais il reste plus pratique de configurer le clavier en azerty.
Pour cela, lancer le bios du raspberry en tapant sudo raspi-config dans la ligne de commande. La configuration du clavier se fait dans « configure_keyboard », celle de la langue dans « change_locale ».
Il faut veiller à autoriser le ssh. Pour cela, aller dans « ssh » et sélectionner « Enable ».
Par défaut, les login et password donc respectivement « pi » et « raspberry ».
 
