# Internet 

Différence entre le "Web" et "Internet".

Inter-Net : Réseaux interconnectés, 40.000 opérateurs AS (Autonomous System)

Si on coupe l'Internet en 2 on se retouve avec 2 réseau indépendant (comme le corail)
* Pas de centre : on peut enlever n'importe quelle partie ça continue de marcher.
* Evidemment vous ne pourrais alors plus accéder à certaine parties du réseau !


Quand vous allumez votre "box" vous agrandissez le réseau Internet !


n'importe quel point du réseau peut émettre et/ou réceptionner des données/paquets (Principe de neutralité du net, souvent débatu ces dernières années...)

Sur le réseau vous êtes identifié à l'aide d'une adresse IP attribuée par l'IANA (comme un numéro de téléphone)

Mais contrairement au réseau téléphonique, Internet est basé sur la "commutation de paquets" (IP)

Analogie postale :)
* si on peut écrire que 10 caractères sur une "lettre (numérotée)" il faut plusieurs "lettres" plusieurs paquets
* Le Bureau de poste est un "routeur". Il y a des LAN (département géographique par exemple) et des WAN (monde entier, enfin là ou y'a la poste!)

Niveau technique s'est basé sur TCP (Transmission Control Protocol) et IP (Internet Protocol).
(peut etre voir les paquets d'une requete HTTP dans wireshark pour le fun)


Le réseau Arpanet adopte le 1er janvier 1983 la suite de protocoles TCP/IP qui sera la base d'Internet.


Petit mot sur le DNS : http://www.commentcamarche.net/contents/518-dns-systeme-de-noms-de-domaine


# URL

![](https://raw.githubusercontent.com/revollat/formation_secu/master/images/format_url.png)

1. Scheme: le protocole utilisé (http, https, ftp, data:, javascript:)
2. Séparateur d'URL hierarchique.
3. Authentification
4. Adresse IPv4, IPv6, nom DNS, ...
5. Port TCP
6. Chemin hierarchique
7. Query string (utile coté serveur)
8. Fragment (Utile coté client)

# HTTP(s)

http://www.commentcamarche.net/contents/520-le-protocole-http
V1.1 actuellement, v2 en cours de déploiement.
Voir requetes dans debugger navigateur (tests avec https://httpbin.org/)
Basé sur TCP/IP (voir paquets d'une requete HTTP, dire un mot sur le DNS)

```bash
$ nc www.perdu.com 80
GET / HTTP/1.1
Host: www.perdu.com

HTTP/1.1 200 OK
Date: Thu, 08 Sep 2016 08:17:53 GMT
Server: Apache
Last-Modified: Thu, 02 Jun 2016 06:01:08 GMT
ETag: "cc-5344555136fe9"
Accept-Ranges: bytes
Content-Length: 204
Vary: Accept-Encoding
Content-Type: text/html

```

# Paradigme Client/Serveur

Typiquement pour une application web on a le serveur web et le navigateur.
Different du mode P2P ou chaque noeud est à la fois client et serveur.

# Coté serveur

Au début de l'Internet du contenu statique est servi par un serveur web

![](http://www.epingle.info/wp-content/uploads/2012/08/640px-First_Web_Server.jpg)

Maintenant Entre la requete (query string, cookies, données postés) et la réponse généré il se passe beaucoup de choses : DataStore, API, ... et ça implique souvent de nombreux serveurs.

## Technologies coté serveur:

* Langage de script : PHP, Python, Ruby
* Application server .NET, Java
* Webservers Apache, IIS, Nginx
* Databases RDBMS, NoSQL
* Autres composants backend : système de fichier, LDAP, webservices tiers, 

# Coté client

## Le navigateur

Bien que de plus en plus d'applications légères basés sur HTML/CSS/JS puissent tourner nativement en dehors d'un navigateur (Github Electron, Phonegap pour les smartphone), y'a meme des interface pour telephone moble entièrement faite avec des techno web (cf. Firefox OS)

Pour ceux qui veulent rentrer dans les détails techniques de l'implémentation d'un navigateur :
http://www.html5rocks.com/en/tutorials/internals/howbrowserswork/

* UI (user interface) c'est ce qui fait que vous allez préférer un navigateur plutot qu'un autre :)
* Un parser (HTML, CSS) qui doit résoudre les ambiguités (balises mal fermés)
* Interpreteur JS
* Un moteur de rendu (implémentation des standards quelquesfois compliqués cf. IE)
* Implémentation réseau / protocole HTT¨P
* Stockage de données : cache, cookies

![](http://www.html5rocks.com/en/tutorials/internals/howbrowserswork/layers.png)

## HTML5 / CSS3

![](http://ctu-ict.net/wp/wp-content/uploads/2015/10/html-css.png)

## Hyperlien

```html
<a href="?redir=/updates/update29.html">What's happening?</a>
```
Le navigateur fait la requete HTTP :
```bash
GET /news/8/?redir=/updates/update29.html HTTP/1.1
```

## Forms

```html
<form action=”/secure/login.php?app=quotations” method=”post”>
username: <input type=”text” name=”username”><br>
password: <input type=”password” name=”password”>
<input type=”hidden” name=”redir” value=”/secure/home.php”>
<input type=”submit” name=”submit” value=”log in”>
</form>
```


```bash
POST /secure/login.php?app=quotations HTTP/1.1
Host: wahh-app.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 39
Cookie: SESS=GTnrpx2ss2tSWSnhXJGyG0LJ47MXRsjcFM6Bd

username=daf&password=foo&redir=/secure/home.php&submit=log+in
```

## Javascript

Cas d'utilisation possible (non exhaustif)

* Valider (coté client) les entrées d'un formulaire. Attention , cette validation doit également être effectuée coté serveur.
* Expérience utilisateur, Ergonomie, cf par exemple les composants JS de Bootstrap ou Foundation
* Interrogation / manipulation du DOM (Document Object Model)
* Requêtes asynchrones (Ajax)
* Faire des jeux dans un navigateur http://phaser.io/ :)
* ...


## DOM

Représentation abstraite du document HTML qui peut être manipulée à partir de l'API (exemples et exercice avec la console javascript).Le parseur DOM est critique pour la sécurité (failles XSS notemment)

```html
<html>
  <body>
    <p>
      Hello World
    </p>
    <div> <img src="example.png"/></div>
  </body>
</html>
```

![](http://www.html5rocks.com/en/tutorials/internals/howbrowserswork/image015.png)


# Le futur

Les application web sont passées du stade monolithique sur un gros serveur, à la forme de micro-services distribué dans le "cloud" utilisant des technologies hétérogènes.

les Web services (Dialogue entre machines plutôt qu'entre homme-machine) deviennent des briques métier importantes dans l'architecture d'une appli web :
Au lieu de (re)développer constamment on se base sur l'expertise d'un provider tiers qui offre un service spécialisé accessible via le web/HTTP 
API Google maps, foursqare, authentification twitter/FB, on peut interroger Wikipedia via une API, ...

Le web tant à devenir une base de donnée structurée géante.

Des nouveau paradigmes pour remplacer les technologies client/server et aller vers du P2P Distribué et décentralisé, résistant à la censure (IPFS par exemple)
