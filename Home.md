# Client et Serveur

### Construire mon socket : 

Pour que le client se connecte au serveur, il aura besoin du nom de l'hôte ainsi que d'un numéro de port.
Il faut introduire le module "socket".
#### Socket : objets qui permettent d'ouvrir une connexion avec une machine locale ou distante et d'échanger avec elle.
Dans le cas d'une connexion TCP, socket prend les deux paramètres suivants, dans l'ordre :
- socket.AF_INET
- socket.SOCK_STREAM

### Connecter mon socket :  

Pour connecter mon socket j'utilise "bind" : connexion_principale.bind((nom_hote, port))

### Faire écouter mon socket : 

Pour que mon socket écoute sur le port défini je dois écrire : connexion_principale.listen(5)

(5) étant le nombre de clients maximum, aucune connexion de plus ne sera possible

### Accepter une connexion venant du client : 

connexion_avec_client, infos_connexion = connexion_principale.accept()

### Création du client : (créer mon socket de la même manière) 

import socket
connexion_avec_serveur = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

### Connecter le client : 

connexion_avec_serveur.connect(('localhost', 12800))


Mon serveur et mon client sont connectés.

### Faire communiquer mes sockets : 
J'utilise "send" pour envoyer et "rcv" pour recevoir.









## Le serveur :

* attend une connexion de la part du client 

* accepte la connexion quand le client se connecte 

* échange des informations avec le client 

* ferme la connexion

## Le client :

* se connecte au serveur 

* échange des informations avec le serveur 

* ferme la connexion