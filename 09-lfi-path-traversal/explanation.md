# Faille 09 — Local File Inclusion (traversée de répertoire)

**OWASP :** A01 – Broken Access Control / A05 – Security Misconfiguration
**Flag :** `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

## De quoi il s’agit
Un paramètre de service de fichiers qui résout l’entrée de l’attaquant en un
chemin du système de fichiers sans le canonicaliser ni le confiner à un
répertoire de base sûr, ce qui permet une traversée `../` vers des fichiers
hors du dossier prévu.

## Comment la faille fonctionne
1. `/project` sert `faq_darkly.pdf` via un paramètre `file` — le sink LFI
   classique.

2. `/etc/passwd` renvoie 403 — certains chemins absolus sont bloqués.

3. `/backup` renvoie 403, mais les **en-têtes de réponse** divulguent la
   cible sensible et l’organisation des fichiers :

   ```text
   x-backup-dest:    localhost:/opt/pocketbase/pb_data
   x-backup-exclude: data/private_notes.txt
   ```

   ![en-têtes backup](Resources/lfi_backup.png)

4. Avec une session étudiant, `file=../private_notes.txt` sort du dossier
   prévu, résout `private_notes.txt` et renvoie le flag :

   ```text
   GET /projects/download?file=../private_notes.txt
   ```

   ![succès](Resources/lfi8.png)

`./exploit.sh` lit les en-têtes, puis demande ce fichier via la traversée.

## Conséquences
Divulgation de fichiers arbitraires côté serveur (notes privées, config,
secrets) hors du répertoire de documents prévu.

## Comment cela aurait pu être évité (remédiation)
- **Canonicaliser** le chemin résolu et vérifier qu’il reste dans un
  répertoire de base explicite ; rejeter tout ce qui en sort (ne pas
  blocklister `../`).
- Préférer servir les documents par **id opaque** depuis une table de
  correspondance, jamais par un chemin fourni par le client. Et cesser de
  divulguer des chemins dans les en-têtes HTTP.
