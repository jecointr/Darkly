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

2. `/etc/passwd` renvoie 403 et une traversée naïve renvoie 404 —
   partiellement durci.

3. Les **en-têtes de réponse** divulguent la cible sensible et l’organisation
   des fichiers :

   ```text
   x-backup-dest:    localhost:/opt/pocketbase/pb_data
   x-backup-exclude: data/private_notes.txt
   ```

4. En faisant varier la profondeur de traversée (le filtre gérait mal `../` à
   une profondeur précise), on résout `private_notes.txt` et on obtient le
   flag.

   ![succès](Resources/lfi8.png)

`./exploit.sh` lit les en-têtes, puis balaie les profondeurs de traversée.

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
