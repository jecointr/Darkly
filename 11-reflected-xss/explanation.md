# Faille 11 — XSS réfléchi (newsletter) — *aucun flag*

**OWASP :** A03:2021 – Injection (XSS)

## De quoi il s’agit
Une entrée utilisateur renvoyée telle quelle dans la réponse HTML sans
encodage de sortie, ce qui exécute un script dans la session de la victime
lorsqu’elle ouvre un lien forgé.

## Comment la faille fonctionne
Le formulaire `/newsletter` fait un POST puis une redirection 302 vers
`/newsletter?email=<saisie>&msg=subscribed`. La bannière « subscribed with: »
rend `email` **sans échappement** (l’attribut `<input value>` est échappé, le
`<div>` de la bannière ne l’est pas — les développeurs en discutent même dans
un commentaire HTML).

```text
http://localhost:4942/newsletter?email=<script>alert(document.cookie)</script>&msg=subscribed
```

Le script s’exécute et affiche le cookie de session (non-`HttpOnly`, faille 17).

## Conséquences
JS arbitraire dans la session d’une victime ; un lien forgé envoyé à un
utilisateur plus privilégié vole son jeton de session.

## Comment cela aurait pu être évité (remédiation)
- **Encodage de sortie** adapté au contexte pour la bannière (échapper
  exactement comme l’attribut `value`) ; ne jamais construire du HTML à
  partir de paramètres de requête bruts.
- Ajouter une **Content-Security-Policy** stricte.
