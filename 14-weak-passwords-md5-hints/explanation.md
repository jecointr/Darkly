# Faille 14 — Mots de passe faibles + indices MD5 exposés — *aucun flag*

**OWASP :** A02:2021 – Cryptographic Failures / A07 – Auth Failures

## De quoi il s’agit
Chaque utilisateur porte un `pw_hint` qui est le **MD5 non salé du mot de
passe**, lisible via l’exposition IDOR/PocketBase — un oracle de mot de passe
cassable hors ligne.

## Comment la faille fonctionne
```python
# md5(pw_hint) cassé contre rockyou.txt  (voir exploit.sh)
# jdoe     => abc123
# benjamin => b3njamin!
```
`benjamin:b3njamin!` est accepté par PocketBase
`/api/collections/users/auth-with-password`, ce qui confirme que l’indice
correspond au mot de passe.

## Conséquences
Prise de contrôle du compte de tout utilisateur au mot de passe faible ; un
MD5 non salé n’offre aucune protection contre les wordlists / rainbow tables.

## Comment cela aurait pu être évité (remédiation)
- **Ne jamais** stocker un indice dérivé du mot de passe.
- Hasher les mots de passe avec **bcrypt/argon2** (salé, lent) ; imposer une
  robustesse minimale.
