# Faille 13 — Secret JWT faible et fuité → forge de session — *aucun flag*

**OWASP :** A02:2021 – Cryptographic Failures / A07 – Auth Failures

## De quoi il s’agit
Le cookie de session est signé en HS256 avec le secret **`42network`** —
devinable et fuité deux fois (base64 dans un post du forum ; `jwt_secret`
dans la config XXE).

## Comment la faille fonctionne (vérifié)
Le serveur **valide** bien la signature — les jetons `alg:none`, avec une
mauvaise clé, et non signés sont tous rejetés (302 → `/login`). Mais il
dérive le rôle effectif de **l’enregistrement en base identifié par `sub`**,
en ignorant le claim `role` du jeton. L’exploit consiste donc à **forger un
jeton correctement signé pour n’importe quel `sub`** :

```python
sig = HMAC_SHA256("42network", header + "." + payload)   # voir exploit.sh
```

Usurper `sub=k1asdfeditojrb4` (wil) renvoie `200` sur `/admin` et
`/staff/dashboard` — contournement d’authentification complet, sans mot de
passe.

## Conséquences
Devenir n’importe quel utilisateur, à n’importe quel niveau de privilège,
sans identifiants.

## Comment cela aurait pu être évité (remédiation)
- Clé de signature longue, aléatoire, **gérée comme un secret** ; la faire
  tourner ; ne jamais l’exposer via des endpoints de config.
- Préférer des sessions côté serveur ou des jetons asymétriques à courte
  durée (RS256).
