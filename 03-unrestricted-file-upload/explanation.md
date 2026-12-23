# Faille 03 — Upload de fichier non restreint → exécution de code

**OWASP :** A05:2021 – Security Misconfiguration / A03 (injection de code)
**Flag :** `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`

## De quoi il s’agit
Un endpoint d’upload qui accepte un fichier sans valider son **type,
son extension et son contenu**, puis le stocke à un endroit où le serveur web
va l’**exécuter**. Cela transforme « stocker ce fichier » en « exécuter mon
code ».

## Comment la faille fonctionne
1. On se connecte en `jdoe` avec la même technique de reset que la faille 02 :
   le jeton est `md5(email)`, et l’e-mail est déjà public depuis la faille 01.
   Une fois cette session `jdoe` ouverte, la page de profil expose un
   **upload d’avatar** — c’est-à-dire un chemin d’écriture vers le système de
   fichiers du serveur.

2. Il n’y a aucun contrôle MIME/extension/contenu, donc un fichier PHP est
   accepté :

   ```php
   <?php echo system('id'); ?>
   ```

3. Lorsque le fichier stocké est servi, le serveur l’exécute et renvoie le flag.

   ![exécution + flag](Resources/ato11.png)

`./exploit.sh` reproduit l’upload avec un payload de preuve de concept minimal.
> Le payload n’exécute que `id` pour *prouver* l’exécution — ce n’est
> volontairement pas un reverse shell armé.

## Conséquences
Exécution de code arbitraire dans le contexte de l’application — compromission
complète de l’application web et de tout ce qu’elle peut atteindre.

## Comment cela aurait pu être évité (remédiation)
- Valider les uploads contre une **liste d’autorisation** d’extensions *et*
  vérifier le vrai type de contenu (magic bytes), pas le `Content-Type` fourni
  par le client.
- **Réécrire les noms de fichiers**, stocker les uploads **hors de la racine
  web**, et les servir depuis un domaine/handler qui n’exécute jamais de code.
- Retirer les droits d’exécution ; scanner et limiter la taille des uploads.
  N’importe laquelle de ces mesures, correctement appliquée, casse la chaîne.
