# Google Workspace CLI + Claude Code

Projet de demonstration pour la video YouTube montrant comment piloter l'ensemble de Google Workspace depuis le terminal avec **`gws` CLI** et **Claude Code**.

## Prerequis

| Outil | Installation |
|-------|-------------|
| **Claude Code** | `npm install -g @anthropic-ai/claude-code` |
| **gws CLI** | Voir [googleworkspace/cli](https://github.com/googleworkspace/cli) |
| **Node.js** | >= 18 |

## Installation

```bash
# 1. Cloner le projet
git clone <repo-url> && cd GCLI

# 2. Installer les skills Google Workspace
claude /install googleworkspace/cli

# 3. Se connecter a Google Workspace
gws auth login
```

L'authentification ouvre le navigateur pour un flow OAuth. Une fois connecte, toutes les commandes `gws` utilisent le token stocke localement.

## Structure du projet

```
GCLI/
  .agents/skills/       # Skills Claude Code pour Google Workspace
    gws-gmail/           #   Gmail : envoyer, lire, trier
    gws-calendar/        #   Calendar : evenements, agenda
    gws-drive/           #   Drive : fichiers, dossiers, partage
    gws-sheets/          #   Sheets : lire, ecrire, ajouter
    gws-docs/            #   Docs : lire, ecrire
    gws-slides/          #   Slides : presentations
    gws-chat/            #   Chat : espaces, messages
    gws-meet/            #   Meet : conferences
    gws-forms/           #   Forms : formulaires
    gws-tasks/           #   Tasks : listes de taches
    gws-keep/            #   Keep : notes
    gws-classroom/       #   Classroom : cours, eleves
    gws-people/          #   People : contacts
    gws-events/          #   Events : abonnements Workspace
    gws-admin-reports/   #   Admin : logs d'audit, rapports
    gws-modelarmor/      #   Model Armor : filtrage de contenu
    gws-shared/          #   Reference partagee (auth, flags)
    gws-workflow/        #   Workflows cross-services
    persona-*/           #   Personas (assistant, PM, support...)
    recipe-*/            #   Recettes pre-construites
  .claude/               # Config Claude Code locale
  skills-lock.json       # Verrouillage des versions de skills
```

## Services Google Workspace disponibles

### Services principaux

| Service | Skill | Commande |
|---------|-------|----------|
| **Gmail** | `gws-gmail` | `gws gmail ...` |
| **Calendar** | `gws-calendar` | `gws calendar ...` |
| **Drive** | `gws-drive` | `gws drive ...` |
| **Sheets** | `gws-sheets` | `gws sheets ...` |
| **Docs** | `gws-docs` | `gws docs ...` |
| **Slides** | `gws-slides` | `gws slides ...` |
| **Chat** | `gws-chat` | `gws chat ...` |
| **Meet** | `gws-meet` | `gws meet ...` |
| **Forms** | `gws-forms` | `gws forms ...` |
| **Tasks** | `gws-tasks` | `gws tasks ...` |
| **Keep** | `gws-keep` | `gws keep ...` |
| **Classroom** | `gws-classroom` | `gws classroom ...` |
| **People** | `gws-people` | `gws people ...` |
| **Admin Reports** | `gws-admin-reports` | `gws admin ...` |

### Workflows cross-services

| Workflow | Description |
|----------|-------------|
| `gws workflow +standup-report` | Resume du matin : reunions du jour + taches ouvertes |
| `gws workflow +meeting-prep` | Preparation de reunion : participants, agenda, docs lies |
| `gws workflow +weekly-digest` | Digest hebdo : reunions de la semaine + emails non lus |
| `gws workflow +email-to-task` | Convertir un email en tache Google Tasks |
| `gws workflow +file-announce` | Annoncer un fichier Drive dans un espace Chat |

## Syntaxe CLI

```bash
gws <service> <resource> [sous-resource] <methode> [flags]
```

### Flags globaux

| Flag | Description |
|------|-------------|
| `--format <FORMAT>` | Format de sortie : `json` (defaut), `table`, `yaml`, `csv` |
| `--dry-run` | Valider localement sans appeler l'API |
| `--sanitize <TEMPLATE>` | Filtrer les reponses via Model Armor |

### Flags de methode

| Flag | Description |
|------|-------------|
| `--params '{"key": "val"}'` | Parametres URL/query |
| `--json '{"key": "val"}'` | Corps de la requete |
| `-o, --output <PATH>` | Sauvegarder la reponse dans un fichier |
| `--upload <PATH>` | Uploader un fichier (multipart) |
| `--page-all` | Auto-pagination (sortie NDJSON) |

### Decouvrir les commandes

```bash
# Lister les ressources d'un service
gws gmail --help

# Inspecter les parametres d'une methode
gws schema gmail.users.messages.list
```

## Exemples d'utilisation avec Claude Code

### Gmail

```
> Montre-moi mes 5 derniers emails non lus
> Envoie un email a alice@example.com avec le sujet "Reunion demain"
> Trie ma boite de reception et resume les emails importants
```

### Calendar

```
> Quel est mon agenda de demain ?
> Cree une reunion "Point projet" mardi a 14h avec bob@example.com
> Trouve un creneau libre cette semaine pour une reunion d'1h
```

### Drive

```
> Liste les fichiers dans mon dossier "Projets"
> Partage ce document avec l'equipe en lecture seule
> Quels sont mes plus gros fichiers sur Drive ?
```

### Sheets

```
> Lis les donnees de la feuille "Ventes Q1"
> Ajoute une ligne avec les valeurs : Produit A, 150, 2024-01-15
> Exporte cette feuille en CSV
```

### Workflows combines

```
> Prepare ma prochaine reunion (participants, agenda, docs)
> Genere mon standup du matin
> Convertis cet email en tache dans ma todo list
```

### Personas

```
> Agis comme mon assistant executif et trie ma boite mail du matin
> En tant que chef de projet, fais le point sur la semaine
> En tant que support client, resume les tickets ouverts
```

## Recettes pre-construites

Le projet inclut des recettes pretes a l'emploi pour les cas d'usage courants :

| Recette | Description |
|---------|-------------|
| `recipe-save-email-attachments` | Sauvegarder les PJ d'emails sur Drive |
| `recipe-create-gmail-filter` | Creer un filtre Gmail automatique |
| `recipe-create-events-from-sheet` | Creer des evenements Calendar depuis un Sheet |
| `recipe-generate-report-from-sheet` | Generer un rapport Docs depuis un Sheet |
| `recipe-send-team-announcement` | Envoyer une annonce equipe (Gmail + Chat) |
| `recipe-post-mortem-setup` | Creer un post-mortem (Doc + Calendar + Chat) |
| `recipe-create-feedback-form` | Creer un formulaire de feedback et l'envoyer |
| `recipe-sync-contacts-to-sheet` | Exporter les contacts vers un Sheet |
| `recipe-plan-weekly-schedule` | Planifier la semaine sur Calendar |
| `recipe-create-expense-tracker` | Creer un suivi de depenses sur Sheets |
| `recipe-block-focus-time` | Bloquer du temps de concentration sur Calendar |
| `recipe-organize-drive-folder` | Organiser une arborescence Drive |
| `recipe-share-doc-and-notify` | Partager un Doc et notifier les collaborateurs |

## Personas disponibles

| Persona | Role |
|---------|------|
| `persona-exec-assistant` | Assistant executif : agenda, inbox, communications |
| `persona-project-manager` | Chef de projet : taches, reunions, documents |
| `persona-team-lead` | Team lead : standups, coordination, communication |
| `persona-sales-ops` | Sales ops : deals, appels, suivi client |
| `persona-customer-support` | Support client : tickets, reponses, escalades |
| `persona-content-creator` | Createur de contenu : creation, organisation, distribution |
| `persona-hr-coordinator` | RH : onboarding, annonces, communications |
| `persona-it-admin` | Admin IT : securite, monitoring, configuration |
| `persona-researcher` | Chercheur : references, notes, collaboration |
| `persona-event-coordinator` | Coordinateur d'evenements : planning, invitations, logistique |

## Securite

- Ne jamais afficher de secrets (cles API, tokens) en clair
- Toujours confirmer avant d'executer des operations d'ecriture/suppression
- Utiliser `--dry-run` pour tester les operations destructives
- Utiliser `--sanitize` pour le filtrage de contenu sensible (PII)

## Liens

- **gws CLI** : [github.com/googleworkspace/cli](https://github.com/googleworkspace/cli)
- **Claude Code** : [claude.com/claude-code](https://claude.com/claude-code)
- **Google Workspace APIs** : [developers.google.com/workspace](https://developers.google.com/workspace)
