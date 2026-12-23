# Faille 17 — Mauvaise configuration de sécurité — *aucun flag*

**OWASP :** A05:2021 – Security Misconfiguration

## De quoi il s’agit
Plusieurs échecs de durcissement qui affaiblissent chacun la plateforme et
raccourcissent d’autres failles.

## Comment la faille fonctionne
```bash
curl -s -D - -o /dev/null http://localhost:4942/
# x-powered-by: Python/3.11 FastAPI/0.104   <- divulgation de stack/version
# x-pocketbase: http://localhost:8090        <- pointe vers le backend
# x-42-internal: campus=paris                <- métadonnées internes
curl -s -D - -o /dev/null http://localhost:4942/backup
# x-backup-exclude: data/private_notes.txt   <- la cible LFI exacte (faille 06)
```
- **Le cookie de session n’est pas `HttpOnly`**. Il n’apparaît qu’après
  connexion :

  ```bash
  curl -s -D - -o /dev/null -X POST http://localhost:4942/login \
       --data-urlencode identity=jdoe --data-urlencode password=abc123
  # set-cookie: session=...; Path=/; SameSite=lax
  # pas de HttpOnly, pas de Secure
  ```

  `document.cookie` renvoie donc le JWT (prouvé dans la faille 11) —
  n’importe quel XSS vole la session.
- **UI admin PocketBase joignable** sur `:8090/_/` (+ identifiants fuités →
  faille 10).

## Conséquences
Fuite d’information qui raccourcit presque toutes les autres failles ; le
passage XSS → prise de contrôle de compte est rendu trivial par le flag de
cookie manquant.

## Comment cela aurait pu être évité (remédiation)
- Retirer `X-Powered-By` et les en-têtes `X-*` custom en production.
- Définir les cookies `HttpOnly`, `Secure`, `SameSite=Strict`.
- Ne jamais exposer la console admin à des réseaux non fiables ; retirer les
  métadonnées de backup.
