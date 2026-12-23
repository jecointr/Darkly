# Faille 03 — Upload de fichier non restreint

**OWASP :** A05:2021 – Security Misconfiguration
**Flag :** `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`

## De quoi il s’agit
Un endpoint d’upload d’avatar qui accepte un fichier sans vérifier qu’il
s’agit bien d’une **image**. Un fichier texte, ou tout autre fichier qui
n’est pas une photo, est stocké et servi depuis le site.

## Comment la faille fonctionne
1. On se connecte en `jdoe` avec la même technique de reset que la faille 02 :
   le jeton est `md5(email)`, et l’e-mail est déjà public depuis la faille 01.
   Une fois cette session `jdoe` ouverte, `/profile/me/settings` expose un
   **upload d’avatar**. Le formulaire poste vers `/upload/avatar`.

2. Il n’y a aucun contrôle d’extension ni de contenu. Un vrai PNG est
   accepté, et aucun flag n’apparaît. Un fichier texte est aussi accepté :

   ```text
   echo 'not an image' > note.txt
   ```

3. L’upload du fichier non image redirige vers
   `/profile/me/settings?upload_flag=FLAG{unr3str1ct3d_upl0ad_g0_brrr}`.
   Le fichier est ensuite servi sous `/static/uploads/`.

   ![flag](Resources/ato11.png)

`./exploit.sh` envoie ce fichier texte avec la session `jdoe` et lit le flag
dans la redirection.

## Conséquences
N’importe quel étudiant connecté peut faire stocker un fichier arbitraire à
la place de son avatar. Le serveur ne limite pas l’upload aux images, et le
fichier reste accessible ensuite.

## Comment cela aurait pu être évité (remédiation)
- Valider les uploads contre une **liste d’autorisation** d’extensions *et*
  vérifier le vrai type de contenu (magic bytes), pas le `Content-Type` fourni
  par le client.
- **Réécrire les noms de fichiers** et stocker les uploads hors d’un chemin
  servi tel quel par le site.
- Limiter la taille des uploads, et ne jamais traiter un avatar comme un
  fichier quelconque.
