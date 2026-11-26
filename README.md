# CV Optimizer — TMC Montréal

Outil interne qui met le CV d'un candidat au format TMC (Word, français ou anglais) et, sur demande, compare ce CV à une description de poste. L'IA utilisée est **Claude Sonnet 5.5** (Anthropic).

> **Responsable de la maintenance :** Aymeric Lefébure — TMC Montréal
> Dernière mise à jour de ce document : novembre 2026

---

## Ce que fait l'outil

| Bouton | Entrées | Résultat |
| --- | --- | --- |
| **CV converti TMC** | CV (requis), description de poste et grille de compétences (optionnelles) | CV au format Word TMC, en français ou en anglais, anonymisé ou non ; grille de compétences insérée en page 2 |
| **Tableau de matching** | CV + description de poste | Tableau domaine par domaine avec un score global ; aide à la décision, la décision reste au recruteur |

Formats acceptés : PDF (y compris scanné, grâce à l'OCR), DOCX, DOC, TXT.

## Vie privée et conformité

Cette section résume les mesures en place. Le détail (flux de données, constats, trame d'EFVP) figure dans le dossier d'audit vie privée tenu par la maintenance.

**Données traitées :** contenu du CV (identité, parcours, formations, certifications, lieu, langues), description de poste, grille de compétences.

**Où vont les données :**

| Étape | Lieu | Conservation |
| --- | --- | --- |
| Dépôt et traitement | Serveur Render (hors Canada) | Fichiers effacés à la fin de chaque traitement, même en cas d'erreur |
| Analyse par l'IA | Anthropic (États-Unis) | 30 jours au plus côté Anthropic, sans utilisation pour l'entraînement |
| Journaux du serveur | Render | Uniquement des informations techniques (durées, nombres, erreurs), aucune donnée de CV |
| Word produit | Poste du recruteur | Selon la politique de conservation de TMC |

**Mesures techniques :**
- Courriels, numéros de téléphone et liens de profils (LinkedIn, etc.) **retirés avant l'envoi à l'IA**.
- Aucun CV n'est stocké dans le code source ni dans son historique.
- Consignes à l'IA : fidélité absolue au CV, aucune invention, ton sobre.
- **Contrôle de fidélité** : après génération, l'outil signale les termes mis en avant qui n'apparaissent pas dans le CV source, pour vérification par le recruteur.
- Option de traitement par l'IA **aux États-Unis uniquement** (variable `AI_US_ONLY=1`, désactivée par défaut, coût +10 %).
- Accès protégé par mot de passe ; comptes individuels désactivables disponibles (Supabase).

**Bonnes pratiques pour les utilisateurs :**
- Retirer la photo et toute donnée sensible inutile (date de naissance, NAS, état civil) avant le dépôt.
- Relire le CV généré avant envoi, en particulier les termes signalés par le contrôle de fidélité.
- Ne pas conserver les Word générés au-delà de la durée prévue par TMC.

## Configuration (variables d'environnement Render)

| Variable | Obligatoire | Rôle |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Oui | Clé de l'API Anthropic (ne jamais la mettre dans le code ni la partager) |
| `APP_PASSWORD` | Oui, sauf comptes individuels | Mot de passe commun d'accès |
| `SUPABASE_URL`, `SUPABASE_KEY` | Non | Active les comptes individuels (clé `service_role` legacy) |
| `BOOTSTRAP_ADMIN_USER`, `BOOTSTRAP_ADMIN_PASSWORD` | Non | Crée le premier compte administrateur si la table des comptes est vide |
| `CLAUDE_MODEL` | Non | Modèle d'IA (par défaut `claude-sonnet-5-5`) |
| `AI_US_ONLY` | Non | `1` pour imposer un traitement de l'IA aux États-Unis uniquement |
| `ADMIN_CODE` | Non | Code secret du tableau de bord d'usage (`?admin=<code>`) ; sans cette variable, le tableau de bord est désactivé |

## Comptes individuels (optionnel)

Table Supabase à créer une fois (SQL Editor) :

```sql
create table cv_users (
  id uuid primary key default gen_random_uuid(),
  username text unique not null,
  password_hash text not null,
  is_active boolean not null default true,
  role text not null default 'user',
  created_at timestamptz not null default now()
);
```

Les mots de passe sont chiffrés (PBKDF2-SHA256). Un administrateur crée, désactive ou réinitialise les comptes depuis le panneau « Administration » de l'outil.

## Architecture

| Fichier | Rôle |
| --- | --- |
| `cv_optimizer.py` | Interface Streamlit : connexion, dépôts, boutons, affichage des résultats |
| `cv_enricher.py` | Lecture des fichiers, masquage des coordonnées, appels à l'IA, garde-fous, génération du Word |
| `auth_supabase.py` | Comptes individuels (optionnel) |
| `Template_FR.docx`, `Template_EN.docx` (+ `_Anonymise`) | Modèles Word TMC |
| `Dockerfile`, `requirements.txt` | Déploiement sur Render |

Déploiement : Render construit l'image Docker à chaque modification de la branche suivie (`main` pour la production).

## Garde-fous techniques

- Lecture des CV longs en morceaux parallèles, rédaction des expériences par paquets : environ 2 minutes pour un CV de 20 pages.
- Réponse de l'IA tronquée ou vide : arrêt avec un message clair, jamais de document vide.
- JSON mal formé : réparation locale, sans nouvel appel à l'IA.
- Langue : détection et traduction automatique des phrases rédigées dans la mauvaise langue.
- Tableau de matching : aucune mention de calcul de score dans les commentaires.

## Historique

| Date | Changement |
| --- | --- |
| Novembre 2026 | Mesures de vie privée (effacement, journaux, masquage des coordonnées, mention exacte), contrôle de fidélité, nettoyage des anciennes versions, documentation |
| Novembre 2026 | Passage à Claude Sonnet 5.5 (retrait de Sonnet 4.5 par Anthropic le 30/11/2026), CV anglais entièrement en anglais |
| Octobre 2026 | CV longs (vitesse et fiabilité), messages d'erreur visibles, comptes individuels |
| Juin 2026 | Refonte : abandon des formats par client, dépôts CV / description de poste / grille, choix FR/EN, anonymisation, qualité de rédaction |
