# Faille 10 — CSRF (pas de validation Origin/Referer côté serveur)

**OWASP :** A01:2021 – Broken Access Control (CSRF)
**Flag :** `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}`

## De quoi il s’agit
`POST /profile/me/settings` (met à jour `first_name`/`last_name`/`campus`)
n’a aucune défense CSRF propre : pas de jeton CSRF dans le formulaire, et
aucune vérification côté serveur de `Origin`/`Referer`. La **seule** chose
entre un attaquant et cet endpoint est l’attribut `SameSite=Lax` du cookie de
session — une mitigation navigateur côté client, au mieux, que le serveur
n’applique pas.

## Comment la faille fonctionne
1. Se connecter normalement et inspecter le cookie de session :

   ![cookie de session](Resources/csrf_origin1.png)

   ```text
   set-cookie: session=eyJhbGciOiJIUzI1NiIs...; Path=/; SameSite=lax
   ```

   Pas de `Secure`, pas de `HttpOnly`, `SameSite=lax`.

2. Le premier réflexe est le contournement classique de `SameSite=Lax` :
   transformer la requête qui modifie l’état en **GET** (Lax laisse encore
   passer le cookie lors d’une navigation GET cross-site de premier niveau).
   Test de `GET /profile/me/settings?first_name=x&...` — impasse : en GET, la
   route ne fait qu’*afficher* la page, elle n’applique jamais la mise à jour.

3. Retour à la base : le serveur vérifie-t-il seulement qui demande ? Envoi
   du vrai `POST /profile/me/settings` dans Burp Repeater, avec un en-tête
   `Origin` complètement faux pointant vers un domaine que nous ne
   possédons pas :

   ![requête/réponse Origin forgé](Resources/csrf_origin2.png)

   ```text
   POST /profile/me/settings HTTP/1.1
   Origin: https://example.com
   Cookie: session=<session valide>

   first_name=CSRF_ORIGIN_TEST&last_name=Doe&campus=Wilcity
   ```

   Cela a simplement fonctionné — `302`, et le flag est revenu dans la
   redirection :

   ```text
   location: /profile/me/settings?csrf_flag=FLAG%7Bcsrf_4ny_0r1g1n_1s_w3lc0m3%7D
   ```

4. **Réserve honnête, testée pour de vrai :** l’exploit classique — un
   `<form method="POST">` cross-origin auto-soumis — a été lancé contre
   l’application en live dans un vrai navigateur Chromium, avec le cookie de
   la victime déjà défini. Résultat : le navigateur a correctement retenu le
   cookie `SameSite=Lax` sur ce POST cross-site et la requête a été renvoyée
   vers `/login`. La version naïve « héberger cette page HTML et attendre »
   de l’attaque ne fonctionne donc **pas** contre un navigateur entièrement
   à jour :

   ```html
   <html><body onload="document.forms[0].submit()">
     <form action="http://127.0.0.1:4942/profile/me/settings" method="POST">
       <input type="hidden" name="first_name" value="PWNED_BY_CSRF">
       <input type="hidden" name="last_name" value="Doe">
       <input type="hidden" name="campus" value="Wilcity">
     </form>
   </body></html>
   ```

   Cela ne rend pas le finding faux — cela signifie que la vraie exposition
   se trouve dans tout ce que `SameSite=Lax` ne couvre pas : un sous-domaine
   same-site contrôlé par l’attaquant, un navigateur ou une webview plus
   ancien/non conforme, un proxy/une extension qui rejoue des requêtes
   capturées, ou simplement un outil HTTP direct (exactement comme le flag
   ci-dessus a été capturé). Le serveur lui-même ne vérifie jamais `Origin` —
   c’est tout le sens du nom du flag : *n’importe quelle origine est la
   bienvenue*.

`./exploit.sh` reproduit la preuve directe de forge de requête (étapes 2/3)
avec curl.

## Conséquences
Les champs de profil de tout utilisateur authentifié peuvent être modifiés
par une requête forgée qui ne provient jamais réellement de l’application —
perte complète d’intégrité d’état pour cet endpoint, et démonstration
classique qu’un seul attribut de cookie côté client portait 100 % de la
protection CSRF de cette application.

## Comment cela aurait pu être évité (remédiation)
- **Ne jamais s’appuyer sur `SameSite` seul.** Valider `Origin` (repli sur
  `Referer`) côté serveur à chaque requête qui modifie l’état, en rejetant
  tout ce qui ne correspond pas à l’origine propre de l’application.
- Utiliser un **jeton CSRF synchronizer** (par session, imprévisible, vérifié
  côté serveur) en plus de `SameSite` — défense en profondeur, pas un seul
  contrôle.
- Si les cookies doivent être lisibles cross-site pour une raison légitime,
  préférer `SameSite=Strict` quand c’est possible et restreindre étroitement
  les cookies (`Secure`, `HttpOnly`, `Path` étroit).
