Le clavier sera configuré en qwerty à l’installation, rien de bien embêtant mais il reste plus pratique
de configurer le clavier en azerty.
Pour cela, lancer le bios du raspberry en tapant sudo raspi-config dans la ligne de commande.
La configuration du clavier se fait dans « configure_keyboard », celle de la langue dans
« change_locale ».
Il faut veiller à autoriser le ssh. Pour cela, aller dans « ssh » et sélectionner « Enable ».
Par défaut, les login et password donc respectivement « pi » et « raspberry ».
