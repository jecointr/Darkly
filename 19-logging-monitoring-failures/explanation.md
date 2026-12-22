# Faille 19 — Défauts de journalisation et de supervision — *aucun flag*

**OWASP :** A09:2021 – Security Logging & Monitoring Failures

## De quoi il s’agit
Aucune journalisation, alerte ou anti-automatisation significative — les
attaques tournent indéfiniment sans être détectées.

## Comment la faille fonctionne
```bash
# 6 connexions erronées -> 302,302,302,302,302,302  (pas de lockout/captcha/throttle)
# télémétrie : accepte n'importe quoi ; le journal de déploiement admet "it's just a console.log"
```
Tout l’audit — guessing d’identifiants, forge de session, XSS contre le bot,
dumps complets de la base — a tourné sans limitation et (de façon observable)
sans alerte.

## Conséquences
Le brute force, l’énumération et l’injection peuvent tourner indéfiniment
sans qu’aucune trace forensique ne soit exploitée.

## Comment cela aurait pu être évité (remédiation)
- Vraie journalisation côté serveur des événements de sécurité + alerting /
  détection d’anomalies.
- **Limitation de débit** sur le login + lockout/captcha ; contrôle d’accès
  sur les données de log.
