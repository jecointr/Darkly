# Faille 04 — Réinitialisation de mot de passe non sécurisée (jeton MD5)

**OWASP :** A07:2021 – Identification & Authentication Failures
**Flag :** `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}`

## De quoi il s’agit
Un flux de réinitialisation de mot de passe dont le « jeton » est
**déterministe et dérivé de données publiques** — ici, `md5(email)`. Quiconque
connaît l’e-mail peut reproduire le jeton hors ligne, donc la réinitialisation
ne prouve rien quant au contrôle de la boîte mail.

## Comment la faille fonctionne
1. Un étudiant, `benjamin`, publie un « PSA » public sur le forum qui expose
   le bug sur lui-même : le lien de reset a fonctionné sans e-mail, le jeton
   était simplement dans l’URL, et c’est littéralement `md5(email)` — en
   ajoutant qu’« une fois connecté, le code de récupération du compte est
   juste là, sur la page des paramètres du profil ». Il nomme à la fois la
   faille et l’endroit où vit son flag.

2. Nous demandons une réinitialisation pour l’e-mail de `benjamin` (public,
   voir faille 01).

3. Décoder le jeton dans l’URL de reset montre qu’il est égal à
   `md5(email_de_benjamin)`.

4. Nous définissons un nouveau mot de passe avec le jeton forgé et nous nous
   connectons en tant que `benjamin`.

5. Exactement comme il l’avait décrit, `/profile/me/settings` a une case
   littéralement intitulée « Account recovery code » — c’est le flag.

   ![flag](Resources/forpass7.png)

`./exploit.sh` calcule le jeton avec `md5sum`, confirme le reset, puis lit le
flag sur `/profile/me/settings`.

## Conséquences
Prise de contrôle complète du compte de **n’importe quel** utilisateur dont
l’e-mail est connu — aucun accès à la boîte mail n’est requis. Combiné à la
faille 01 (e-mails publics), c’est universel.

## Comment cela aurait pu être évité (remédiation)
- Les jetons de reset doivent être **à haute entropie (CSPRNG), à usage
  unique, limités dans le temps, et liés côté serveur** au compte — stockés
  hashés et invalidés à l’usage.
- Ne jamais dériver un jeton d’un identifiant public ; le valider **côté
  serveur** contre un état stocké (pas côté client).
