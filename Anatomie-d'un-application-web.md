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

***

# HTTP(s)

Basé sur TCP/IP
http://www.commentcamarche.net/contents/520-le-protocole-http
V1.1 actuellement, v2 en cours de déploiement.
Voir requetes dans debugger navigateur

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
