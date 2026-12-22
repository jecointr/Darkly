# Faille 12 — Redirection ouverte — *aucun flag*

**OWASP :** A01:2021 – Broken Access Control (redirection non validée)

## De quoi il s’agit
Un endpoint de redirection qui envoie les utilisateurs vers une URL prise
dans un paramètre de requête, sans la valider contre une liste
d’autorisation.

## Comment la faille fonctionne
```bash
curl -s -D - "http://localhost:4942/redirect?next=https://evil.example.com"
# HTTP/1.1 307 Temporary Redirect
# location: https://evil.example.com
```
`next` est suivi vers n’importe quel hôte externe (une URL protocol-relative
`//evil.com` fonctionne).

## Conséquences
Hameçonnage / collecte d’identifiants sous un domaine de confiance ; peut
fuiter des jetons lorsqu’il est chaîné avec des flux de type OAuth.

## Comment cela aurait pu être évité (remédiation)
- Liste d’autorisation limitée aux **chemins internes uniquement** ; rejeter
  les URL absolues, avec schéma, et `//`.
- Si des liens externes sont requis, afficher une page intermédiaire et
  signer la cible.
