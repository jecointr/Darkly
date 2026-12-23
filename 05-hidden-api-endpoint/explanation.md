# Faille 05 — Endpoint API caché / contrôle d’accès insuffisant

**OWASP :** A01:2021 – Broken Access Control (aussi A05 misconfiguration)
**Flag :** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

## De quoi il s’agit
S’appuyer sur `robots.txt` (ou l’obscurité) pour « cacher » un endpoint
sensible. L’authentification seule ne suffit pas : il faut aussi vérifier
que l’appelant a le droit de lire ces notes.

## Comment la faille fonctionne
1. `robots.txt` interdit plusieurs chemins à forte valeur — une carte toute
   faite pour un attaquant. La plupart renvoient 403 ou des redirections.
   `/api/grades` redirige un invité vers `/login`.

   ![robots.txt](Resources/robots.png)

2. Une fois connecté, n’importe quel compte peut lire `/api/grades`.
   Connecté en `jdoe`, la réponse contient le flag. Le paramètre `student`
   permet aussi de lire les notes d’un autre étudiant.

   ![flag des notes](Resources/api2.png)

`./exploit.sh` récupère `robots.txt`, se connecte, puis lit `/api/grades`.

## Conséquences
N’importe quel utilisateur authentifié peut lire des notes qui devraient
rester limitées à leur propriétaire ou au staff ; la liste de `robots.txt`
accélère aussi la découverte de toutes les autres routes sensibles.

## Comment cela aurait pu être évité (remédiation)
- **`robots.txt` n’est pas un contrôle d’accès.** Protéger les endpoints
  sensibles par une vraie authentification + autorisation, qu’ils soient
  listés ou non.
- Ne renvoyer que les notes de l’appelant, sauf pour un rôle staff.
- Ne pas énumérer les chemins privés dans `robots.txt` ; renvoyer 401/403
  pour un accès non autorisé plutôt que de servir les données.
