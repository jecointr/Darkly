# Faille 01: IDOR

**OWASP :** A01:2021 – Broken Access Control
**Flag :** `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}`

## Principe
Un IDOR, c’est quand une ressource est désignée par un identifiant dans la
requête, et que le serveur la renvoie sans vérifier que le demandeur a le
droit de la lire. Ici, un invité peut ouvrir le profil d’un autre utilisateur
en changeant cet identifiant.

## Comment la faille fonctionne
1. En tant qu’**invité** (sans connexion), le forum contient un post
   « scheduled maintenance » avec un lien **View profile**.

2. Le suivre charge le profil d’un autre utilisateur, avec des données internes
   exposées à un visiteur non authentifié. Le profil est adressé par un id
   opaque, donc n’importe quel id peut être substitué.

3. Le profil porte même une note privée légendée *« Only visible to wil »*,
   visible pour nous, et le flag.

   ![flag](Resources/idor3.png)

Lancer `./exploit.sh` pour reproduire avec une requête HTTP brute, sans cookie
de session.

## Conséquences
N’importe quel attaquant non authentifié peut lire les données privées de
chaque utilisateur (e-mail, notes privées, rôle). L’e-mail fuité sert ensuite
à la prise de contrôle de compte des failles 02 et 03.

## Remédiation
- Imposer l’autorisation **côté serveur, par objet, à chaque requête**.
  Vérifier que le propriétaire de la session a le droit de lire *cet*
  enregistrement avant de le renvoyer.
- Ne renvoyer que les champs auxquels l’appelant a droit (vue publique vs vue
  propriétaire).
- Ne jamais s’appuyer sur l’obscurité d’un id ; traiter toute référence
  d’objet comme contrôlée par l’attaquant.
