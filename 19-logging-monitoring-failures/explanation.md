# Faille 19: Défauts de journalisation et de supervision, aucun flag

**OWASP :** A09:2021 – Security Logging & Monitoring Failures

## Principe
Aucune journalisation, alerte ou anti-automatisation significative. Les
attaques tournent indéfiniment sans être détectées.

## Comment la faille fonctionne
```bash
# 6 connexions erronées -> 302,302,302,302,302,302  (pas de lockout/captcha/throttle)
# télémétrie : accepte n'importe quoi ; le journal de déploiement admet "it's just a console.log"
```
Pendant l’audit, les essais d’identifiants, la forge de session, le XSS contre
le bot et les dumps de la base ont tourné sans limitation et sans alerte
visible.

## Conséquences
Le brute force, l’énumération et l’injection peuvent tourner indéfiniment
sans qu’aucune trace forensique ne soit exploitée.

## Remédiation
- Vraie journalisation côté serveur des événements de sécurité + alerting /
  détection d’anomalies.
- **Limitation de débit** sur le login + lockout/captcha ; contrôle d’accès
  sur les données de log.
