# Faille 05 — Endpoint API caché / non protégé

**OWASP :** A01:2021 – Broken Access Control (aussi A05 misconfiguration)
**Flag :** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

## De quoi il s’agit
S’appuyer sur `robots.txt` (ou l’obscurité) pour « cacher » un endpoint
sensible au lieu de le protéger par authentification et autorisation.

## Comment la faille fonctionne
1. `robots.txt` interdit plusieurs chemins à forte valeur — une carte toute
   faite pour un attaquant. La plupart renvoient 403 ou des redirections, mais
   l’un d’eux est simplement public.

   ![endpoints robots](Resources/api1.png)

2. `/api/grades` renvoie des données à un invité non authentifié, y compris
   le flag.

   ![flag des notes](Resources/api2.png)

`./exploit.sh` récupère `robots.txt` puis frappe l’endpoint non protégé.

## Conséquences
Divulgation non authentifiée de données qui devraient exiger une
autorisation ; la liste de `robots.txt` accélère aussi la découverte de
toutes les autres routes sensibles.

## Comment cela aurait pu être évité (remédiation)
- **`robots.txt` n’est pas un contrôle d’accès.** Protéger les endpoints
  sensibles par une vraie authentification + autorisation, qu’ils soient
  listés ou non.
- Ne pas énumérer les chemins privés dans `robots.txt` ; renvoyer 401/403
  pour un accès non autorisé plutôt que de servir les données.
