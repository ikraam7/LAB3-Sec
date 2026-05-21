# LAB 3 : Observation du trafic HTTP(S) Android avec Burp Suite

## 1. Introduction

Ce lab a pour objectif de mettre en place un proxy d’observation entre un Android Emulator et une cible autorisée afin d’analyser le trafic HTTP et de comprendre le rôle de Burp Suite dans l’observation des échanges réseau.

Burp Suite est utilisé comme point de passage entre le navigateur Android et le serveur web. Le trafic du navigateur est envoyé vers Burp, puis Burp relaie les requêtes vers la cible. Cela permet d’observer les requêtes, les en-têtes, les paramètres, les cookies et les réponses.

Ce lab est réalisé uniquement dans un environnement de test, avec des sites autorisés, sans comptes personnels et sans données sensibles.

---

## 2. Objectifs du lab

Les objectifs pédagogiques de ce lab sont :

- Configurer Burp Suite comme proxy d’observation.
- Vérifier que le proxy listener de Burp est actif.
- Configurer le proxy dans Android Emulator.
- Vérifier que le navigateur Android envoie son trafic via Burp.
- Capturer des requêtes HTTP dans l’onglet HTTP history.
- Lire une requête HTTP en mode Raw.
- Identifier les éléments importants d’une requête HTTP.
- Utiliser l’onglet Inspector pour analyser les headers, cookies et paramètres.
- Comprendre la différence entre observation passive et interception active.
- Réaliser une interception contrôlée avec Burp.
- Comprendre le rôle d’un certificat CA pour l’analyse HTTPS en laboratoire.
- Nettoyer l’environnement à la fin du lab.

---

## 3. Environnement utilisé

| Élément | Valeur |
|---|---|
| Outil principal | Burp Suite Community |
| Machine hôte | Windows |
| Terminal utilisé | PowerShell |
| Appareil Android | Android Emulator |
| Modèle d’émulateur | Pixel 2 XL |
| Navigateur Android | Chrome |
| Adresse proxy côté émulateur | 10.0.2.2 |
| Port proxy Burp | 8080 |
| Cibles de test | http://example.com, http://neverssl.com |

Dans Android Emulator, l’adresse `10.0.2.2` permet d’accéder à la machine hôte depuis l’émulateur. Le port `8080` correspond au port du proxy listener de Burp Suite.

---

## 4. Préparation du dossier de travail

Ce dossier contient les fichiers utilisés durant le lab :

```text
LAB3-Sec/
│
├── captures/
│   ├── 01_burp_intercept_off.png
│   ├── 02_proxy_listener_8080.png
│   ├── 03_ipconfig_ip_hote.png
│   ├── 04_android_proxy_manual.png
│   ├── 05_http_history_requetes.png
│   ├── 06_details_requete_raw.png
│   ├── 07_inspector_headers_params.png
│   ├── 08_intercept_requete_en_attente.png
│   ├── 09_intercept_off_apres_test.png
│   ├── 10_install_certificate_android.png
│   ├── 11_proxy_desactive.png
│  
└── rapport.md
  
```

---

## 5. Préparation de Burp Suite

La première étape consiste à ouvrir Burp Suite Community et à préparer l’environnement de proxy.

Étapes réalisées :

1. Lancer Burp Suite Community.
2. Choisir un projet temporaire.
3. Utiliser la configuration par défaut de Burp.
4. Aller dans l’onglet `Proxy`.
5. Ouvrir l’onglet `Intercept`.
6. Vérifier que l’interception est désactivée au début.

État attendu :

    Intercept is off

L’interception doit être désactivée au début afin de ne pas bloquer la navigation pendant la configuration.

<p align="center">
<img width="970" height="782" alt="01_burp_intercept_off" src="https://github.com/user-attachments/assets/9695a025-4bd8-446c-b055-5be61cfca811" />
</p>

Analyse :

Burp Suite est prêt à recevoir le trafic, mais il ne bloque pas les requêtes. Cette configuration est utile pour observer le trafic de manière passive.

---

## 6. Vérification du Proxy Listener

Après le lancement de Burp Suite, il faut vérifier que le proxy listener est actif.

Étapes réalisées :

1. Aller dans `Settings`.
2. Ouvrir la section `Tools`.
3. Aller dans `Proxy`.
4. Vérifier la partie `Proxy listeners`.
5. Vérifier qu’un listener est actif sur le port `8080`.

Configuration observée :

    Status  : Running / Enabled
    Address : 127.0.0.1
    Port    : 8080
<p align="center">
<img width="1127" height="486" alt="02_proxy_listener_8080" src="https://github.com/user-attachments/assets/7a916f8c-38ac-4d96-947c-f6a380e9c557" />
</p>
Analyse :

Le proxy listener de Burp écoute sur le port `8080`. Ce port doit être utilisé dans la configuration proxy de l’émulateur Android. Si le listener est désactivé, aucune requête ne pourra être capturée par Burp.

---

## 7. Identification de l’adresse de la machine hôte

Sur Windows, l’adresse IP de la machine hôte peut être vérifiée avec la commande suivante dans PowerShell :

    ipconfig

Cette commande affiche les interfaces réseau et leurs adresses IPv4.
<p align="center">
<img width="952" height="182" alt="03_ipconfig_ip_hote" src="https://github.com/user-attachments/assets/b85b19e7-dfb3-4a30-96bd-bf73fcee9700" />
</p>

Observation :

L’adresse IPv4 locale de la machine hôte permet d’identifier le réseau utilisé. Cependant, dans le cas d’un Android Emulator, l’adresse utilisée pour joindre la machine hôte est généralement :

    10.0.2.2

Configuration retenue pour ce lab :

    Proxy hostname : 10.0.2.2
    Proxy port     : 8080

Analyse :

L’adresse `10.0.2.2` est utilisée dans l’émulateur Android pour communiquer avec la machine hôte. Elle permet au navigateur Android d’envoyer ses requêtes vers Burp Suite.


---

## 8. Configuration du proxy dans Android Emulator

Après la vérification de Burp et de l’émulateur, le proxy a été configuré dans Android Emulator.

Étapes réalisées dans l’émulateur :

1. Ouvrir `Settings`.
2. Aller dans `Network & internet`.
3. Aller dans `Internet`.
4. Sélectionner le réseau actif, par exemple `AndroidWifi`.
5. Modifier le réseau.
6. Ouvrir les options avancées.
7. Choisir `Proxy : Manual`.
8. Renseigner l’adresse et le port du proxy.

Configuration utilisée :

    Proxy hostname : 10.0.2.2
    Proxy port     : 8080
<p align="center">
<img width="320" alt="04_android_proxy_manual" src="https://github.com/user-attachments/assets/844ce7df-6669-4e3d-8408-9606385cb372" />
</p>

Analyse :

Cette configuration force le navigateur Android à envoyer son trafic vers Burp Suite. Sans cette étape, les requêtes partiraient directement vers Internet et ne seraient pas visibles dans Burp.

---

## 9. Premier test HTTP

Après la configuration du proxy, un premier test HTTP a été réalisé depuis Chrome dans l’émulateur Android.

Cibles de test utilisées :

    http://example.com
    http://neverssl.com

Dans Burp Suite, l’onglet utilisé est :

    Proxy > HTTP history

Résultat attendu :

Une ou plusieurs requêtes doivent apparaître dans l’historique HTTP de Burp.

Exemple de requête attendue :

    GET / HTTP/1.1
    Host: example.com
    User-Agent: Mozilla/5.0
    Accept: text/html
<p align="center">
<img width="947" height="257" alt="05_http_history_requetes" src="https://github.com/user-attachments/assets/7142eb02-9157-4e98-9bd9-5df5bfa6da71" />
</p>

Analyse :

La présence de requêtes dans `HTTP history` confirme que le trafic du navigateur Android passe bien par Burp Suite. Cette étape valide la configuration du proxy côté Android.

---


## 10. Analyse d’une requête HTTP en mode Raw

Une requête capturée dans `HTTP history` a été sélectionnée pour être analysée.

Étapes réalisées :

1. Aller dans `Proxy`.
2. Ouvrir `HTTP history`.
3. Sélectionner une requête HTTP.
4. Ouvrir la partie `Request`.
5. Sélectionner l’affichage `Raw`.

Éléments observés :

- Méthode HTTP.
- Chemin demandé.
- Domaine cible.
- Version HTTP.
- User-Agent.
- En-têtes HTTP.
- Cookies éventuels.
- Paramètres éventuels.

Exemple de structure d’une requête HTTP :

    GET / HTTP/1.1
    Host: example.com
    User-Agent: Mozilla/5.0
    Accept: text/html
    Connection: close
<p align="center">
<img width="961" height="742" alt="06_details_requete_raw" src="https://github.com/user-attachments/assets/8e4b2d15-04b5-41f8-9136-b3bf9b46660c" />
</p>

Analyse :

La requête observée utilise la méthode `GET`. Elle est envoyée vers une cible autorisée. Les en-têtes HTTP permettent d’identifier le navigateur, le domaine demandé et le type de contenu accepté.

Aucune donnée personnelle ou sensible n’a été utilisée pendant ce test.

---

## 11. Analyse structurée avec Inspector

Burp Suite propose aussi une lecture structurée des requêtes grâce à l’onglet `Inspector`.

Étapes réalisées :

1. Sélectionner une requête dans `HTTP history`.
2. Ouvrir l’onglet `Inspector`.
3. Observer les différentes sections.

Éléments observables dans Inspector :

- Request attributes.
- Query parameters.
- Body parameters.
- Cookies.
- Headers.
<p align="center">
<img width="431" height="552" alt="07_inspector_headers_params" src="https://github.com/user-attachments/assets/b3256411-2bf5-488f-acfd-5134309aae59" />
</p>

Analyse :

L’onglet `Inspector` facilite la lecture des informations présentes dans la requête. Il permet de séparer les headers, les cookies et les paramètres. Cette vue est utile pour analyser rapidement les données envoyées par le navigateur Android.

---

## 12. Observation passive avec HTTP history

L’observation passive correspond à l’utilisation de l’onglet :

    Proxy > HTTP history

Dans ce mode, Burp Suite ne bloque pas les requêtes. Il les laisse passer normalement et les enregistre dans l’historique.

Caractéristiques de l’observation passive :

- Les pages se chargent normalement.
- Les requêtes sont visibles dans Burp.
- Le trafic n’est pas interrompu.
- L’analyste peut consulter les requêtes après leur passage.

Analyse :

Ce mode est adapté à l’observation et à la documentation. Il permet de comprendre le comportement réseau sans perturber l’utilisateur ou l’application.

---

## 13. Interception active avec Intercept

L’interception active correspond à l’utilisation de l’onglet :

    Proxy > Intercept

Dans ce mode, Burp bloque temporairement les requêtes avant de les envoyer au serveur.

Caractéristiques de l’interception active :

- La requête est affichée dans Burp avant son envoi.
- Le navigateur peut rester en chargement.
- L’analyste peut observer la requête en attente.
- La requête doit être envoyée avec le bouton `Forward`.

Dans ce lab, la requête n’a pas été modifiée. L’objectif est uniquement pédagogique.

---

## 14. Interception contrôlée

Pour démontrer l’interception active, une interception contrôlée a été réalisée.

Étapes réalisées :

1. Aller dans Burp Suite.
2. Ouvrir `Proxy > Intercept`.
3. Activer l’interception.

État attendu :

    Intercept is on

4. Retourner dans Chrome Android.
5. Rafraîchir une page HTTP autorisée.
6. Revenir dans Burp.
7. Observer la requête bloquée.
8. Ne pas modifier la requête.
9. Prendre une capture.
10. Cliquer sur `Forward`.

Exemple de requête interceptée :

    GET / HTTP/1.1
    Host: example.com
    User-Agent: Mozilla/5.0
    Accept: text/html
<p align="center">
<img width="797" height="372" alt="08_intercept_requete_en_attente" src="https://github.com/user-attachments/assets/990dc0da-05a3-445e-887d-d3a0a2b99595" />
</p>

Analyse :

Cette capture montre que Burp Suite intercepte activement la requête. Le navigateur attend la réponse car la requête est bloquée dans Burp. Cette étape montre que Burp peut agir comme un point de passage entre le client Android et le serveur.

---

## 15. Envoi de la requête avec Forward

Après observation de la requête interceptée, la requête a été envoyée au serveur avec le bouton :

    Forward

Aucune modification n’a été effectuée sur la requête.

Analyse :

Le bouton `Forward` permet de laisser passer la requête vers le serveur. Dans ce lab, cette action sert uniquement à terminer l’interception contrôlée sans modifier le trafic.

---

## 16. Désactivation de l’interception

Après le test, l’interception a été désactivée pour ne pas bloquer la navigation.

État final attendu :

    Intercept is off
<p align="center">
<img width="761" height="102" alt="09_intercept_off_apres_test" src="https://github.com/user-attachments/assets/9f2ed22f-1e2e-49bb-9542-fb1c7ebff282" />
</p>

Analyse :

Il est important de désactiver l’interception après le test. Si `Intercept is on` reste activé, toutes les requêtes suivantes peuvent rester bloquées dans Burp et le navigateur peut sembler ne plus fonctionner.

---

## 17. Différence entre HTTP history et Intercept

| Élément | HTTP history | Intercept |
|---|---|---|
| Type d’analyse | Passive | Active |
| Effet sur la navigation | Ne bloque pas | Bloque temporairement |
| Objectif | Observer les requêtes passées | Observer une requête avant son envoi |
| Modification de requête | Non nécessaire | Possible, mais non utilisée dans ce lab |
| Utilisation dans ce lab | Analyse et preuves | Démonstration contrôlée |

Analyse :

`HTTP history` est utilisé pour observer le trafic sans l’interrompre. `Intercept` est utilisé pour bloquer temporairement une requête et montrer que Burp se trouve bien entre le client Android et le serveur.

---

## 18. Test HTTPS et principe du certificat CA

HTTPS protège les communications entre le client et le serveur grâce au chiffrement TLS. Contrairement à HTTP, le contenu HTTPS ne peut pas être lu directement par un proxy sans configuration de confiance.

Lorsqu’un navigateur Android accède à un site HTTPS, il vérifie le certificat du site. Si Burp Suite se place entre le navigateur et le site, le navigateur doit faire confiance au certificat généré par Burp. Pour cela, un certificat CA de laboratoire peut être installé dans l’émulateur.

Sans certificat CA installé, Chrome peut afficher une erreur de certificat.

Analyse :

Cette erreur montre que HTTPS protège le trafic contre l’interception non autorisée. Pour analyser HTTPS dans un lab, il faut installer un certificat CA de test dans un environnement contrôlé. Ce certificat ne doit pas être installé sur un téléphone personnel.

---

## 19. Observation de l’écran d’installation du certificat

Dans Android Emulator, l’écran d’installation du certificat peut être consulté depuis les paramètres de sécurité.

Chemin possible :

    Settings > Security > Encryption & credentials > Install a certificate

Types de certificats visibles :

    CA certificate
    VPN & app user certificate
    Wi-Fi certificate
<p align="center">
<img width="320" alt="10_install_certificate_android" src="https://github.com/user-attachments/assets/e9ad004c-8301-407e-af98-f3906aa8715a" />
</p>

Analyse :

Le certificat `CA certificate` permet d’ajouter une autorité de certification de confiance. En laboratoire, il peut être utilisé pour permettre l’analyse HTTPS avec Burp. Cependant, son usage doit rester temporaire, limité à l’émulateur et documenté dans le rapport.

---

## 21. Nettoyage de fin de séance

À la fin du lab, il faut remettre l’environnement dans un état propre.

Étapes réalisées :

1. Ouvrir les paramètres Android.
2. Aller dans `Network & internet`.
3. Aller dans `Internet`.
4. Sélectionner le réseau actif.
5. Modifier le réseau.
6. Ouvrir les options avancées.
7. Remettre le proxy sur `None` ou `Off`.
8. Enregistrer.

État attendu :

    Proxy : None
<p align="center">
<img width="320" alt="11_proxy_desactive" src="https://github.com/user-attachments/assets/495de20e-93c7-4e1b-98f8-d0c684b60e2c" />
</p>

Si un certificat CA de laboratoire a été installé, il doit aussi être supprimé.

Chemin possible :

    Settings > Security > Encryption & credentials > Trusted credentials > User

Analyse :

Le nettoyage permet d’éviter que le trafic des prochaines séances continue à passer par Burp. Il permet aussi d’éviter de laisser un certificat de laboratoire installé dans l’émulateur.

---

## 22. Résultats obtenus

| Test | Résultat |
|---|---|
| Lancement de Burp Suite | Réussi |
| Vérification de l’interception désactivée | Réussi |
| Vérification du proxy listener | Réussi |
| Identification de l’adresse hôte | Réussi |
| Configuration du proxy Android | Réussi |
| Capture HTTP dans Burp | Réussi |
| Observation d’une page Burp dans Chrome | Réussi |
| Analyse Raw d’une requête | Réussi |
| Analyse avec Inspector | Réussi |
| Interception contrôlée | Réussi |
| Envoi avec Forward | Réussi |
| Désactivation de l’interception | Réussi |
| Compréhension du rôle du certificat CA | Réussi |
| Nettoyage final | Réalisé |

---




## 23. Analyse de sécurité

L’observation du trafic HTTP montre que certaines informations peuvent être visibles lorsqu’une communication n’est pas chiffrée.

Informations observables dans une requête HTTP :

- Méthode HTTP.
- URL.
- Domaine cible.
- Chemin demandé.
- Paramètres dans l’URL.
- En-têtes HTTP.
- Cookies éventuels.
- User-Agent.
- Type de contenu accepté par le navigateur.

Risques potentiels :

- Exposition de données dans l’URL.
- Transmission de cookies sans protection suffisante.
- Absence de chiffrement avec HTTP.
- Possibilité d’observation du trafic par un proxy placé sur le chemin réseau.
- Risque de fuite de tokens si l’application envoie des informations sensibles dans les paramètres.

Bonnes pratiques recommandées :

- Utiliser HTTPS au lieu de HTTP.
- Éviter de transmettre des tokens dans l’URL.
- Limiter les données envoyées par l’application.
- Sécuriser les cookies côté serveur.
- Utiliser l’attribut `Secure` pour les cookies transmis en HTTPS.
- Utiliser l’attribut `HttpOnly` pour protéger les cookies contre certains accès côté client.
- Ne jamais installer un certificat CA de test sur un téléphone personnel.
- Supprimer le certificat de laboratoire après la séance.
- Documenter le contexte de chaque capture.

---

## 24. Checkpoints de validation

| Checkpoint | État |
|---|---|
| Burp Suite lancé correctement | Validé |
| Intercept désactivé au début | Validé |
| Proxy listener actif | Validé |
| Port proxy identifié | Validé |
| Adresse hôte identifiée | Validé |
| Proxy Android configuré en mode Manual | Validé |
| Host proxy configuré avec 10.0.2.2 | Validé |
| Port proxy configuré avec 8080 | Validé |
| Requêtes visibles dans HTTP history | Validé |
| Requête analysée en mode Raw | Validé |
| Headers observés | Validé |
| Inspector utilisé | Validé |
| Interception contrôlée réalisée | Validé |
| Requête envoyée avec Forward | Validé |
| Intercept désactivé après le test | Validé |
| Principe HTTPS expliqué | Validé |
| Nettoyage final réalisé | Validé |


---

## 25. Conclusion

Ce lab a permis de configurer Burp Suite comme proxy entre un Android Emulator et une cible autorisée. La configuration du proxy Android avec l’adresse `10.0.2.2` et le port `8080` a permis de faire passer le trafic du navigateur Android par Burp Suite.

L’onglet `HTTP history` a permis d’observer le trafic de manière passive. Cette observation a permis d’identifier les éléments importants d’une requête HTTP, comme la méthode, l’URL, le domaine, les en-têtes, les cookies et les paramètres.

L’onglet `Intercept` a permis de démontrer l’interception active. Une requête a été bloquée temporairement dans Burp, observée, puis envoyée avec le bouton `Forward`. La requête n’a pas été modifiée, car l’objectif du lab était uniquement l’observation.

Le lab a aussi permis de comprendre la différence entre HTTP et HTTPS. HTTP peut être observé directement lorsqu’il passe par le proxy, tandis que HTTPS repose sur le chiffrement TLS. Pour analyser HTTPS dans un environnement de laboratoire, un certificat CA de test peut être nécessaire. Ce certificat doit être utilisé uniquement dans l’émulateur et supprimé à la fin du lab.

Enfin, ce lab montre que la qualité d’une analyse réseau ne dépend pas uniquement de l’outil utilisé, mais aussi de la bonne configuration de l’environnement, de la précision des captures et de la documentation du contexte.


---

## 26. Auteure

Réalisé par : Ikram Laabouki

Module : Sécurité des Applications Mobiles

Établissement : ENSA Marrakech
