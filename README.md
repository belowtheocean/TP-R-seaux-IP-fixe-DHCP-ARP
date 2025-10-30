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

# Partie 4 – Passer le client en DHCP

Pour cette partie, j’ai configuré ma machine cliente afin qu’elle obtienne automatiquement son adresse IP via le serveur DHCP.

J’ai d’abord libéré le bail actuel puis relancé une demande de bail DHCP :
sudo dhclient -r enp0s8
sudo dhclient -v enp0s8

La commande dhclient -v a bien affiché les étapes classiques du protocole DHCP :

DHCPDISCOVER → la requête envoyée par le client
DHCPOFFER → réponse du serveur (192.168.56.101)
DHCPREQUEST → demande de validation du bail
DHCPACK → confirmation finale du serveur

Ensuite, j’ai vérifié l’adresse reçue : ip -4 a show enp0s8

→ la machine cliente a obtenu l’adresse 192.168.56.11/24, provenant bien du serveur DHCP.

Enfin, j’ai consulté le fichier des baux sur le client : cat /var/lib/dhcp/dhclient.leases

Ce fichier confirme que :

l’adresse allouée est 192.168.56.11,
le serveur DHCP est 192.168.56.101,
les DNS utilisés sont 8.8.8.8 et 1.1.1.1.

<img width="1217" height="720" alt="image" src="https://github.com/user-attachments/assets/8cbaba62-d2a1-4e16-b321-266901e31e0b" />
<img width="1205" height="723" alt="image" src="https://github.com/user-attachments/assets/820b837b-751f-4889-a611-253059eeb429" />

Conclusion : la VM cliente obtient automatiquement son adresse IP depuis le serveur DHCP, et la configuration dynamique fonctionne parfaitement.

# 5) Manipulations / scénarios supplémentaires

Pour terminer le TP, j’ai choisi d’expliquer et d’analyser le fonctionnement du réseau et du service DHCP à partir des résultats obtenus précédemment.

1. Processus complet quand la VM cliente ping la VM serveur

Quand la machine cliente envoie un ping vers le serveur, elle commence par envoyer une requête ARP pour savoir à quelle adresse MAC correspond l’adresse IP du serveur.
Une fois cette information reçue, elle peut envoyer le paquet ICMP “echo request” (le ping).
Le serveur répond ensuite par un ICMP “echo reply”, ce qui confirme que la communication entre les deux machines fonctionne.
L’ordre des échanges est donc : ARP → ICMP Request → ICMP Reply.

2. Différence entre IP statique, DHCP et réservation par MAC

• Une IP statique est configurée manuellement sur la machine. Elle ne change pas, mais demande une gestion manuelle.

• Une IP fournie par DHCP est attribuée automatiquement par le serveur dans la plage d’adresses définie.

• Une réservation DHCP par adresse MAC permet d’associer une adresse IP fixe à une machine précise : même si elle demande une IP via DHCP, elle recevra toujours la même.

3. Entrée ARP permanente et son utilité

Une entrée ARP permanente est une association IP ↔ MAC enregistrée de façon fixe dans la table ARP.
Contrairement à une entrée normale (temporaire), elle ne disparaît pas avec le temps ou après un redémarrage. En laboratoire, c’est utile pour éviter les erreurs pendant les tests réseau et garder des correspondances stables.

4. Deux machines avec la même IP sur le réseau local

Si deux machines utilisent la même adresse IP, cela crée un conflit d’adresse.
Les deux hôtes se répondent en même temps, ce qui provoque des pertes de paquets ou des erreurs de connexion. Ce genre de situation rend la communication instable, voire impossible, sur le LAN.

En résumé :
Toutes les manipulations et vérifications montrent que le service DHCP fonctionne correctement, que les échanges ARP et ICMP sont cohérents, et que la configuration du réseau local est opérationnelle.
