# Faille 18 — Composants vulnérables et obsolètes — *aucun flag*

**OWASP :** A06:2021 – Vulnerable & Outdated Components

## De quoi il s’agit
Faire tourner des dépendances anciennes, ou volontairement affaiblies, avec
des problèmes connus.

## Comment la faille fonctionne
La stack annonce ses versions exactes (`uvicorn/0.24.0`, `FastAPI/0.104`,
PocketBase `0.22.4`), et le commentaire HTML du journal de déploiement admet :
```text
v1.3.4 — wil — "disabled defusedxml temporarily" (6 months ago)
v1.3.7 — emilie reported: replace stdlib xml.etree with defusedxml
```
Utiliser `xml.etree` de la stdlib au lieu de `defusedxml` est la **cause
racine** de la XXE (faille 07).

## Conséquences
Les composants désactivés/anciens sont la cause directe de bugs exploitables
(XXE) et exposent l’application à des CVE connus dans les versions épinglées.

## Comment cela aurait pu être évité (remédiation)
- Réactiver `defusedxml` (ou `lxml` avec la résolution d’entités désactivée).
- Garder les dépendances à jour et épinglées sur des versions maintenues ;
  ne pas annoncer les versions dans les en-têtes.
