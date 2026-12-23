# Faille 16 — Divulgation de données sensibles / schéma et BOLA — *aucun flag*

**OWASP :** A01 – Broken Access Control (BOLA) / A05 – Misconfiguration

## De quoi il s’agit
Des endpoints fuient des informations internes : un endpoint de schéma/debug
d’API, et un endpoint d’objet unique qui renvoie des champs privés pour
**n’importe quel** id d’objet (Broken Object-Level Authorisation).
Une session est exigée, mais n’importe quel compte connecté suffit.

## Comment la faille fonctionne
Un invité est redirigé vers `/login`. Une fois connecté, les deux routes
répondent :

```bash
# 1) Schéma interne : champs modifiables, enum des rôles, et le sink d'injection
curl -s -b "session=<session valide>" http://localhost:4942/api/docs-internal
# 2) BOLA : champs privés pour N'IMPORTE QUEL id
curl -s -b "session=<session valide>" http://localhost:4942/api/users/<victim_id>
# private_note, pw_hint, recovery_code
```
`/api/docs-internal` donne à un attaquant la liste des champs de mass
assignment (faille 08) et le point d’injection des notes (faille 15).

## Conséquences
Une feuille de route pour toutes les autres attaques, plus la divulgation
directe des notes privées et des indices de mot de passe d’autres
utilisateurs.

## Comment cela aurait pu être évité (remédiation)
- Retirer les endpoints de documentation interne/debug de la production.
- Imposer une **autorisation par objet** sur `/api/users/{id}` (ne renvoyer
  que les champs privés de l’appelant).
