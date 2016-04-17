La racine des fichiers pour l’accessibilité au
serveur web se trouve:

```bash
cd ~/pimonitor-master/views
```

Vous avez besoin de lancer le serveur web pour pouvoir voir une interface avec les commandes: 

```bash
sudo node ~/pimonitor-master/bin/www
```

Nous avons réalisé une interface qui agit directement sur les diodes du GPIO et qui visualise l’état du processeur et autres composants du Raspberry.

Pour voir l'interface il faut aller sur un browser et tapper l'addresse IP du Raspberry avec le port 3000 (example 10.23.10.18:3000) . Pour savoir l'addresse IP, tapper le commande:

```bash
ifconfig
```
