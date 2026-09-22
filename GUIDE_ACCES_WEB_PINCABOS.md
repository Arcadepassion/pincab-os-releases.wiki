# Accès web distant PincabOS — Guide d'utilisation

Ce guide accompagne `pincab_web_config.py`, le petit serveur qui permet de modifier
la configuration de votre cabinet depuis un navigateur, sur place ou à distance.

## 1. Premier lancement

1. Placez `pincab_web_config.py` dans le dossier du cabinet, à côté de `pincab_setup.py`.
2. Double-cliquez dessus (ou lancez `python pincab_web_config.py` depuis une console).
3. Au tout premier lancement, une fenêtre de console vous demande de choisir :
   - un **identifiant** (pas d'espace, pas de `:`) ;
   - un **mot de passe** (8 caractères minimum, pas un mot de passe trop courant).
4. Le navigateur s'ouvre automatiquement sur la page, qui vous demande ces identifiants.
5. Gardez la fenêtre de console ouverte : c'est elle qui fait tourner le serveur.
   La fermer (ou faire Ctrl+C dedans) arrête l'accès web.

Ces identifiants sont stockés (hachés, jamais en clair) dans `pincab_web_auth.json`,
à côté du script. **Ne partagez pas ce fichier** : il est propre à votre cabinet.

## 2. Autoriser l'accès dans le pare-feu Windows

Au premier lancement, Windows affiche une fenêtre « Le Pare-feu Windows Defender a
bloqué certaines fonctionnalités de cette application ». Cochez au moins **Réseaux
privés** puis cliquez sur *Autoriser l'accès*. Sans ça, les autres appareils de votre
réseau ne pourront pas ouvrir la page.

## 3. Utilisation depuis un autre appareil du même réseau

La console affiche une ou plusieurs adresses du type :

```
http://192.168.1.XX:8189
```

Ouvrez cette adresse dans le navigateur de votre téléphone, tablette ou autre PC
connecté au même Wi-Fi/réseau que le cabinet.

## 4. Utilisation à distance avec Tailscale

Tailscale relie deux appareils par un réseau privé chiffré, sans rien ouvrir sur la
box internet.

**Retenez cette règle avant tout le reste : votre propre cabinet → même compte
Tailscale des deux côtés. Le cabinet de quelqu'un d'autre → chacun son propre
compte, jamais le même.** Se connecter avec le compte Tailscale d'un ami pour
« être sur son réseau » donnerait accès à tous ses appareils, pas seulement à son
cabinet — ce n'est pas ce qu'on veut.

| Cas | Comptes Tailscale | Méthode |
|---|---|---|
| Configurer **votre** cabinet depuis un autre endroit | Le même compte, sur les deux appareils | 4.1 — connexion directe |
| Dépanner le cabinet **d'un ami** | Deux comptes séparés, un par personne | 4.2 — partage d'un seul appareil |

Avant d'installer Tailscale, sachez aussi que l'installateur peut lui-même
déclencher une demande d'autorisation du pare-feu Windows (en plus de celle pour
`pincab_web_config.py`, section 2) — acceptez-la aussi, sinon Tailscale ne pourra
pas établir la connexion.

### 4.1. Votre propre cabinet (même compte Tailscale des deux côtés)

1. Créez un compte sur [tailscale.com](https://tailscale.com) si vous n'en avez pas
   (gratuit pour un usage personnel).
2. Installez l'application Tailscale **sur le PC du cabinet**, connectez-vous avec
   votre compte.
3. Installez Tailscale de la même façon **sur l'appareil distant** (votre PC du
   travail, votre téléphone...), avec **le même compte**.
4. Les deux appareils apparaissent maintenant dans votre « tailnet ». Pour trouver
   l'adresse du PC cabinet : faites un clic droit sur l'icône Tailscale dans la
   barre des tâches Windows (à côté de l'horloge) — la liste des appareils avec
   leur adresse `100.x.x.x` s'affiche directement, sans terminal.
5. Depuis l'appareil distant, ouvrez `http://100.x.x.x:8189` (remplacez par
   l'adresse réelle) et connectez-vous avec vos identifiants web habituels.

### 4.2. Configurer le cabinet d'un ami (deux comptes Tailscale différents)

Ici, vous et votre ami avez chacun votre propre compte Tailscale : il ne s'agit pas
de rejoindre le même tailnet (ça donnerait accès à tous ses appareils), mais d'utiliser
la fonction **de partage d'un seul appareil** de Tailscale.

**Chez votre ami :**
1. Il installe Tailscale sur son PC cabinet et se connecte avec **son propre compte**.
2. Il lance `pincab_web_config.py` comme d'habitude (section 1).
3. Il va sur la [console d'administration Tailscale](https://login.tailscale.com/admin/machines),
   page **Machines**, trouve son PC cabinet dans la liste.
4. Il clique sur les options de cet appareil et choisit **Share** (Partager) — puis
   envoie l'invitation par e-mail ou génère un lien qu'il vous transmet.
   (Il doit être propriétaire ou administrateur de son compte Tailscale pour voir
   cette option — en usage personnel gratuit, c'est automatiquement le cas.)

**Chez vous :**
5. Vous installez Tailscale sur votre propre appareil et vous connectez avec **votre
   propre compte** (pas celui de votre ami).
6. Vous acceptez l'invitation reçue (par e-mail, ou en ouvrant le lien qu'il vous a
   envoyé), en vous connectant à Tailscale si demandé.
7. Le PC cabinet de votre ami apparaît alors dans **votre** application Tailscale
   (visible uniquement par vous, pas par le reste de son réseau), avec sa propre
   adresse `100.x.x.x` — repérable de la même façon qu'en 4.1 (clic droit sur
   l'icône Tailscale).
8. Ouvrez `http://100.x.x.x:8189` dans votre navigateur, saisissez les identifiants
   web que votre ami vous a donnés (ceux de son `pincab_web_auth.json`, pas les
   vôtres) — vous voilà sur la configuration de son cabinet.

Cette méthode ne lui donne accès à rien d'autre chez vous, et ne vous donne accès à
rien d'autre chez lui que ce seul PC.

### 4.3. Alternative sans Tailscale

Redirection de port sur la box + nom de domaine dynamique : possible, mais expose le
cabinet directement sur Internet. Dans ce cas, activez le HTTPS intégré (voir
section 6) ou passez par un reverse proxy HTTPS. Voir la discussion complète avec
Claude pour le détail des étapes si vous choisissez cette voie.

### 4.4. Limite à connaître

Le cabinet distant doit être **allumé et `pincab_web_config.py` lancé** au moment où
vous voulez vous connecter — comme pour n'importe quel site web, si le serveur est
éteint, personne ne peut y accéder. Il n'existe pas de copie de la configuration
ailleurs que sur le PC du cabinet lui-même.

## 5. Avant de dépanner : la checklist réseau

La grande majorité des « ça ne marche pas » viennent du réseau, pas de PincabOS.
Avant de chercher un bug dans la configuration, vérifiez dans l'ordre :

1. **Le PC du cabinet est-il allumé ?**
2. **La fenêtre de `pincab_web_config.py` est-elle toujours ouverte ?** (fermée par
   erreur = plus aucun accès, même en local)
3. **L'icône Tailscale est-elle connectée (verte) des deux côtés** — chez vous et
   chez la personne dépannée ?
4. **L'adresse `100.x.x.x` utilisée est-elle la bonne ?** Elle peut changer si
   l'appareil a été retiré puis rajouté au tailnet — mieux vaut la revérifier plutôt
   que de supposer qu'elle n'a pas bougé.
5. **Les identifiants saisis sont-ils bien ceux du cabinet distant** (celui qu'on
   dépanne), pas les vôtres ?

Si tout est correct mais que la page ne charge toujours pas, un test réseau pur
permet de savoir si le problème vient de Tailscale ou de PincabOS : ouvrez une
invite de commande et lancez :

```
tailscale ping 100.x.x.x
```

(remplacez par l'adresse de l'appareil distant). Une réponse `pong from ...`
confirme que le réseau fonctionne — le problème est donc ailleurs (script arrêté,
mauvais port, mauvais identifiants). Une absence de réponse ou une erreur indique
un problème Tailscale à régler avant d'aller plus loin.

## 6. Mot de passe oublié

Sur le PC du cabinet, fermez le serveur web (fermez sa console ou Ctrl+C), puis relancez :

```
python pincab_web_config.py --changer-identifiants
```

Vous pourrez alors définir un nouvel identifiant/mot de passe.
Vous pouvez aussi les changer directement depuis l'onglet **Accès distant** de la
page, une fois connecté.

## 7. Activer le HTTPS (optionnel)

Inutile en réseau local ou via Tailscale (déjà protégés). Utile uniquement si vous
exposez le cabinet directement sur Internet (section 4, méthode alternative).

Déposez vos certificat et clé, nommés exactement :
- `pincab_web_cert.pem`
- `pincab_web_key.pem`

à côté de `pincab_web_config.py`. Ils sont détectés automatiquement au prochain
démarrage — rien à modifier dans le script. Sans ces fichiers, le serveur continue
en HTTP normalement.

## 8. Le fichier `pincab_web_auth.json`

Ce fichier contient le hachage (pas le mot de passe en clair) de vos identifiants
d'accès web. Il est créé automatiquement au premier lancement, à côté du script.
Ne le copiez pas d'un cabinet à un autre : chaque cabinet doit avoir ses propres
identifiants.

## 9. Limites actuelles

- Le cabinet doit être allumé et `pincab_web_config.py` lancé pour être joignable
  (voir 4.4) — il n'existe pas de copie de la configuration stockée ailleurs.
- La page s'affiche dans la langue configurée sur le cabinet (menu déroulant en
  haut à droite pour changer l'affichage) ; certains libellés très spécifiques
  peuvent encore apparaître en français selon la version du fichier de traduction.
