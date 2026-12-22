# Faille 01 — Contrôle d’accès défaillant (IDOR)

**OWASP :** A01:2021 – Broken Access Control
**Flag :** `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}`

## De quoi il s’agit
Le contrôle d’accès défaillant, c’est l’échec à imposer *ce qu’un acteur
authentifié (ou non authentifié) a le droit de faire*. Ici, la forme concrète
est une **référence directe d’objet non sécurisée (IDOR)** : une ressource est
adressée par un identifiant dans la requête, et le serveur la sert à *quiconque
la demande*, sans vérifier que le demandeur est autorisé pour cet objet précis.

## Comment la faille fonctionne
1. En tant qu’**invité** (sans connexion), le forum contient un post
   « scheduled maintenance » avec un lien **View profile**.

   ![lien du forum](Resources/idor1.png)

2. Le suivre charge le profil d’un autre utilisateur — des données internes
   exposées à un visiteur non authentifié. Le profil est adressé par un id
   opaque, donc n’importe quel id peut être substitué.

   ![profil de la victime](Resources/idor2.png)

3. Le profil porte même une note privée légendée *« Only visible to wil »* —
   visible pour nous — et le flag.

   ![flag](Resources/idor3.png)

Lancer `./exploit.sh` pour reproduire avec une requête HTTP brute, sans cookie
de session.

## Conséquences
N’importe quel attaquant non authentifié peut lire les données privées de
chaque utilisateur (e-mail, notes privées, rôle). C’est aussi le **premier
maillon de la chaîne** : l’e-mail fuité alimente la prise de contrôle de
compte des failles 02/04.

## Comment cela aurait pu être évité (remédiation)
- Imposer l’autorisation **côté serveur, par objet, à chaque requête** —
  vérifier que le propriétaire de la session a le droit de lire *cet*
  enregistrement avant de le renvoyer.
- Ne renvoyer que les champs auxquels l’appelant a droit (vue publique vs vue
  propriétaire).
- Ne jamais s’appuyer sur l’obscurité d’un id ; traiter toute référence
  d’objet comme contrôlée par l’attaquant.
