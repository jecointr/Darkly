# Darkly v2 — Projet de sécurité web 42

Audit offensif de la plateforme **Darkly** (réseau 42, sujet v6.0).
La cible est l’application web sur `http://localhost:4942` (avec un backend
PocketBase sur `http://localhost:8090`). Tout ici a été réalisé uniquement
contre la cible web autorisée — **l’appliance / la VM / l’OS n’ont jamais été
touchés**, conformément au périmètre du sujet.

> **Walkthrough combiné :** [`walkthrough.md`](walkthrough.md) — l’audit
> illustré complet (recon → chaque flag → faiblesses bonus).

Le sujet indique que la plateforme contient **19 vulnérabilités cachant 10 flags**,
réparties en deux parties : la **partie obligatoire** demande 6 flags (4 obtenus
en élevant ses privilèges dans l’application, étape par étape, jusqu’à
administrateur, plus 2 au choix) sur 10 vulnérabilités expliquées, et la
**partie bonus** — évaluée seulement si la partie obligatoire est parfaite —
demande 4 flags supplémentaires (10 au total) sur 5 vulnérabilités de plus,
dont au moins une ne donne aucun flag. Ce dépôt couvre les deux : les 10 flags
sont récupérés dans les failles 01–10, et le bonus est presque doublé avec
neuf faiblesses supplémentaires (11–19) expliquées sans flag — soit
19 vulnérabilités distinctes, exactement le total annoncé par le sujet pour
la plateforme.

## Organisation du dépôt

Chaque vulnérabilité vit dans **son propre dossier** (comme le suggère le sujet),
contenant :

- `exploit.sh` — un script qui reproduit l’exploitation (écrit par moi ; **aucun** outil clé en main du type sqlmap)
- `explanation.md` — le fonctionnement, l’**impact**, et **comment cela aurait pu être évité** (remédiation)
- `flag` — le jeton récupéré, lorsque la faille en donne un
- `Resources/` — captures d’écran / preuves

## Flags récupérés (10)

| # | Faille | Flag |
|---|--------|------|
| 01 | [Contrôle d’accès défaillant / IDOR](01-broken-access-control-idor/) | `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}` |
| 02 | [Réinitialisation de mot de passe non sécurisée (jeton md5)](02-insecure-password-reset/) | `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}` |
| 03 | [Upload de fichier non restreint](03-unrestricted-file-upload/) | `FLAG{unr3str1ct3d_upl0ad_g0_brrr}` |
| 04 | [Endpoint API caché](04-hidden-api-endpoint/) | `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}` |
| 05 | [XSS stocké (bot de modération)](05-stored-xss/) | `FLAG{xss_st0r3d_1s_n0t_4_f34tur3_w1l}` |
| 06 | [LFI / traversée de répertoire](06-lfi-path-traversal/) | `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}` |
| 07 | [CSRF — pas de validation Origin/Referer](07-csrf-origin-validation/) | `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}` |
| 08 | [Mass Assignment](08-mass-assignment/) | `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}` |
| 09 | [XXE → SSRF](09-xxe-to-ssrf/) | `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}` |
| 10 | [Élévation de privilèges via PocketBase](10-privilege-escalation-pocketbase/) | `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}` |

## Faiblesses supplémentaires expliquées (sans flag)

| # | Faille | OWASP |
|---|--------|-------|
| 11 | [XSS réfléchi (newsletter)](11-reflected-xss/) | A03 |
| 12 | [Redirection ouverte](12-open-redirect/) | A01 |
| 13 | [Secret JWT faible / fuité → forge de session](13-jwt-weak-secret-forgery/) | A02/A07 |
| 14 | [Mots de passe faibles + indices MD5 exposés](14-weak-passwords-md5-hints/) | A02/A07 |
| 15 | [Injection de filtre PocketBase](15-pocketbase-filter-injection/) | A03 |
| 16 | [Divulgation de données sensibles et BOLA](16-sensitive-data-disclosure-bola/) | A01/A05 |
| 17 | [Mauvaise configuration de sécurité](17-security-misconfiguration/) | A05 |
| 18 | [Composants vulnérables et obsolètes](18-outdated-components/) | A06 |
| 19 | [Défauts de journalisation et de supervision](19-logging-monitoring-failures/) | A09 |

**Total : 10 flags récupérés (6 obligatoires + 4 bonus), 19 vulnérabilités expliquées (10 obligatoires + 9 bonus) — exactement le total annoncé par le sujet pour la plateforme.**

## Lancer un exploit

```bash
# la plupart des scripts prennent une URL BASE et, si besoin, un cookie SESSION
BASE=http://localhost:4942 ./01-broken-access-control-idor/exploit.sh
SESSION=<cookie-etudiant> ./08-mass-assignment/exploit.sh
SESSION=<cookie-etudiant> ./07-csrf-origin-validation/exploit.sh
```
