# Faille 06 — Mass Assignment

**OWASP :** A08:2021 – Software & Data Integrity / A01 – Broken Access Control
**Flag :** `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`

## De quoi il s’agit
Le framework lie les champs de la requête entrante **directement au modèle de
données** sans liste d’autorisation, donc un client peut définir des champs
que le développeur croyait internes — ici, le `role` qui contrôle le
privilège.

## Comment la faille fonctionne
1. En tant qu’étudiant, les privilèges sont minimaux — l’objectif est de
   devenir staff du campus.

   ![rôle étudiant](Resources/ma1.png)

2. Un indice dans `/staff` suggère `PATCH /api/profile`.

   ![indice staff](Resources/ma2.png)

3. Avec Burp Repeater, une requête normale est transformée en
   `PATCH /api/profile` avec un corps portant le champ privilégié :

   ```http
   PATCH /api/profile HTTP/1.1
   Content-Type: application/json
   Cookie: session=<session étudiant>

   {"role":"cadet"}
   ```

   ![requête patch](Resources/ma7.png)

4. Le serveur renvoie `200 OK`, applique le changement, et la Staff Area se
   débloque avec le flag.

   ![staff area](Resources/ma9.png)
   ![flag](Resources/ma10.png)

`./exploit.sh` reproduit le PATCH avec curl.

## Conséquences
Élévation de privilèges verticale en une seule requête — aucune interaction
admin, aucun autre bug requis.

## Comment cela aurait pu être évité (remédiation)
- **Ne jamais lier des champs privilégiés depuis l’entrée utilisateur.**
  Utiliser des DTO d’entrée explicites / des champs en liste d’autorisation
  pour les mises à jour de profil.
- Rendre les attributs liés à l’autorisation (`role`, `is_admin`, `verified`)
  modifiables uniquement via un chemin de code séparé, autorisé côté serveur.
