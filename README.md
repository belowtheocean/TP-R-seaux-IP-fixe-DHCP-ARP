# TP6-Réseaux-IP-fixe-DHCP-ARP

# 1. Configuration initiale (IP statique)

J’ai commencé par attribuer des adresses IP fixes aux deux machines dans le même sous-réseau.
Ensuite, j’ai testé la connectivité avec un ping entre les deux VM.
Le test a été concluant : les deux machines se répondent bien.

J’ai ensuite vérifié la table ARP avec la commande : arp -n

<img width="1919" height="879" alt="image" src="https://github.com/user-attachments/assets/c209dc78-24d0-4e56-aaf0-5110126fcbf7" />

→ On y retrouve bien l’adresse MAC de l’autre machine.

# Partie 2 – Observation et manipulation d’ARP

Pour cette partie, j’ai commencé par afficher la table ARP de ma machine avec la commande : arp -a

<img width="1919" height="735" alt="image" src="https://github.com/user-attachments/assets/9b4b9fe5-e7fb-444a-91f6-8a7c1016a60a" />

J’ai pu voir plusieurs interfaces avec leurs adresses IP, leurs adresses physiques (MAC) et le type de chaque entrée (statique ou dynamique).

Ensuite, j’ai voulu vider le cache ARP pour observer ce qu’il se passe quand on le réinitialise.
Comme je suis sous Windows, j’ai utilisé la commande suivante en mode administrateur : netsh interface ip delete arpcache

Après exécution, j’ai refait un : arp -a

Et j’ai constaté que la table ARP s’était bien vidée.
Il ne restait plus que quelques adresses multicast ou broadcast (224.x.x.x, 239.x.x.x), ce qui est normal car ce sont des adresses réservées au système.

<img width="1919" height="480" alt="image" src="https://github.com/user-attachments/assets/f80ed2da-b350-4202-ad53-77c5b561e3d3" />

# Partie 3 - Installation et configuration du serveur DHCP

J’ai ensuite installé le service DHCP sur ma machine serveur avec la commande : sudo apt install isc-dhcp-server -y

L’installation s’est bien déroulée et le service s’est configuré automatiquement.
On voit bien à la fin du terminal que les liens symboliques ont été créés pour que le service démarre avec le système.

<img width="1215" height="717" alt="image" src="https://github.com/user-attachments/assets/ef4804be-8b0f-48ca-b8eb-0bf62bad61a8" />

Ensuite, j’ai modifié le fichier principal de configuration du DHCP : sudo nano /etc/dhcp/dhcpd.conf

J’y ai ajouté ma propre configuration à la fin du fichier pour définir le sous-réseau et la plage d’adresses IP que le serveur distribuera aux clients.
Voici le bloc ajouté :

subnet 192.168.56.0 netmask 255.255.255.0 {
  range 192.168.56.10 192.168.56.100;
  option routers 192.168.56.1;
  option domain-name-servers 8.8.8.8;
  default-lease-time 600;
  max-lease-time 7200;
}

Cette configuration indique que le serveur attribuera des adresses comprises entre 192.168.56.10 et 192.168.56.100, avec 192.168.56.1 comme passerelle, et utilisera 8.8.8.8 comme serveur DNS.
Le bail par défaut est de 10 minutes, et le maximum de 2 heures.

J’ai ensuite enregistré et quitté le fichier avec Ctrl + O, puis Ctrl + X.

<img width="1919" height="1007" alt="image" src="https://github.com/user-attachments/assets/4f87f442-83c9-476b-9bc7-0bcfe8579ada" />

Après la configuration, j’ai redémarré le service DHCP pour appliquer les changements : sudo systemctl restart isc-dhcp-server

Ensuite, j’ai vérifié son état avec : sudo systemctl status isc-dhcp-server

Le service est bien actif (running), ce qui confirme qu’il fonctionne correctement.
Il est maintenant prêt à attribuer automatiquement des adresses IP aux machines clientes connectées sur le même réseau.

Au premier démarrage du service, j’ai eu un message d’erreur m’indiquant : No subnet declaration for enp0s3 (10.0.2.15)

Cela signifiait que le serveur DHCP essayait aussi de fonctionner sur l’interface réseau liée à Internet (NAT), alors que je voulais qu’il tourne uniquement sur le réseau interne de mes deux VM.

Pour corriger ça, j’ai édité le fichier suivant : sudo nano /etc/default/isc-dhcp-server

Et j’ai précisé l’interface à utiliser : INTERFACESv4="enp0s8"

Après avoir enregistré et quitté le fichier, j’ai redémarré le service :
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server

Cette fois, tout est bien configuré : le serveur est actif et écoute sur l’interface enp0s8.
On voit également dans les logs qu’il démarre sans erreur et qu’il est prêt à distribuer des adresses IP sur le bon réseau.

<img width="1919" height="998" alt="image" src="https://github.com/user-attachments/assets/a9ab3df8-e88c-4f56-8f3e-a2ef74189db2" />
<img width="1917" height="997" alt="image" src="https://github.com/user-attachments/assets/1a48b264-974c-4ef6-b2cd-d82f5ed9bd66" />

# Partie 4 - Passage du client en DHCP

J’ai ensuite configuré ma machine cliente pour qu’elle obtienne automatiquement son adresse IP depuis le serveur DHCP.
Pour cela, j’ai ouvert le fichier de configuration réseau : sudo nano /etc/netplan/01-netcfg.yaml

J’y ai ajouté la configuration suivante :

network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      dhcp4: true

Je n’ai pas encore appliqué les modifications avec netplan apply afin d’éviter une coupure réseau pendant le TP,
mais la configuration est prête à être testée dès que tout le reste sera en place.

<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/5cf31cef-f82f-44bf-b4e2-409db46f129a" />

# Partie 5 - Vérification et gestion du DHCP côté client

Une fois la configuration DHCP prête sur la machine cliente, j’ai vérifié le bon fonctionnement du serveur et du bail DHCP.
Même si je n’ai pas appliqué la configuration tout de suite (pour éviter une coupure de connexion), voici les commandes que j’aurais utilisées pour tester la communication avec le serveur :

# 1. Libération du bail DHCP
sudo dhclient -r

Cette commande permet de libérer l’adresse IP actuelle du client (elle envoie une requête DHCPRELEASE au serveur).
Cela simule une déconnexion propre du réseau.
