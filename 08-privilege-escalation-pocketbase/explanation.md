# Faille 08 — Élévation de privilèges via PocketBase

**OWASP :** A01 – Broken Access Control / A05 – Security Misconfiguration
**Flag :** `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`

## De quoi il s’agit
Identifiants admin fuités et statiques + console d’admin backend joignable =
contrôle total de la base, qui contourne tout le modèle de rôles de
l’application.

## Comment la faille fonctionne
1. La XXE (faille 07) a fuité les identifiants admin PocketBase ; l’en-tête
   `x-pocketbase` pointe vers `http://localhost:8090/_/`. La connexion expose
   chaque utilisateur et chaque collection.

   ![données admin](Resources/pea1.png)
   ![fiche utilisateur](Resources/pea2.png)

2. Nous pouvons modifier n’importe quel enregistrement — par exemple élever
   notre propre rôle à `god`.

   ![édition du rôle](Resources/pea3.png)
   ![terminé](Resources/pea4.png)

3. En énumérant les collections, `internal_audit` contient le flag.

   ![flag](Resources/pea6.png)

`./exploit.sh` s’authentifie auprès de l’API admin et lit la collection.

## Conséquences
Compromission complète de la base — lire/modifier chaque utilisateur, rôle et
enregistrement. C’est le sommet de l’échelle de privilèges (administrateur de
l’application).

## Comment cela aurait pu être évité (remédiation)
- Ne jamais exposer la console d’admin backend à des réseaux non fiables ; la
  lier à localhost + VPN/bastion uniquement.
- Utiliser des identifiants admin **forts et uniques**, issus d’un gestionnaire
  de secrets (pas partagés, pas fuitables via la config) ; les faire tourner.
- Garder les secrets hors de tout endpoint atteignable via des bugs de l’app
  (voir faille 07).
