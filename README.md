# rodlc-toolkit — Plugin Claude Code

Config Claude Code optimisée issue de la formation rodlc.
Skills, hook de sécurité, et serveurs MCP pré-configurés.

> **Pour Claude Code** : lis ce fichier et guide l'utilisateur étape par étape.
> Chaque section est autonome. Commence par l'Étape 1, puis demande ce qu'il veut configurer.

---

## Ce qui est inclus

### Skills

| Skill | Commande | Description |
|-------|----------|-------------|
| diagram | `/rodlc-toolkit:diagram` | 9 types de diagrammes ASCII (timeline, flowchart, funnel...) |
| audit | `/rodlc-toolkit:audit` | Revue qualité en 9 dimensions (code, config, business...) |
| verify | `/rodlc-toolkit:verify` | Validation d'implémentation contre un plan |
| yt-transcript | `/rodlc-toolkit:yt-transcript` | YouTube → résumé structuré (nécessite yt-dlp) |
| summarize | `/rodlc-toolkit:summarize` | Résumé multi-format : PDF, SRT, MHTML, TXT, URL |

### Hook de sécurité

`safe-bash.sh` — actif automatiquement sur toutes les commandes Bash. Bloque :
- Injection dynamique (`eval`, `exec`, `base64 -d`, `bash -c`)
- Exfiltration réseau (`curl POST`, `wget --post`, `nc`, `/dev/tcp`)
- Git destructif (`reset --hard`, `push --force`, `clean -f`)
- Lecture de fichiers sensibles (`.env`, `id_rsa`, `.pem`, `.key`)
- Commandes système dangereuses (`dd`, `mkfs`, `chmod -R 777`)

### Serveurs MCP

5 serveurs MCP pré-configurés (forks personnels optimisés).

| MCP | Utilité | Upstream officiel |
|-----|---------|-------------------|
| Notion | Lire/écrire dans Notion | [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) |
| Gmail | Lire/écrire des emails | [anthropics/gmail-mcp](https://github.com/anthropics/gmail-mcp) |
| Google Calendar | Agenda et événements | [nspady/google-calendar-mcp](https://github.com/nspady/google-calendar-mcp) |
| Memory Service | Mémoire persistante Claude | [dosuken123/mcp-memory-service](https://github.com/dosuken123/mcp-memory-service) |
| Raycast Clipboard | Historique presse-papier | — (original rodlc, macOS uniquement) |

---

## Étape 1 — Installer le plugin

> **Claude Code** : exécute cette commande pour l'utilisateur ou demande-lui de la taper.

```
/plugin marketplace add rodlc/claude-code-plugins
```

Une fois installé, les skills sont disponibles immédiatement.

**Test rapide :** demande à Claude de générer un diagramme :
```
/rodlc-toolkit:diagram architecture microservices
```

---

## Étape 2 — Skills document (xlsx, pdf, pptx, docx)

Ces skills ne sont pas dans ce plugin (licence Anthropic).
Installe-les depuis le marketplace officiel :

```
/plugin marketplace add anthropics/skills
```

---

## Étape 3 — Configurer les MCPs (optionnel)

> **Claude Code** : demande à l'utilisateur quels MCPs il veut configurer.
> Chaque section ci-dessous est indépendante — il peut en faire un, plusieurs, ou aucun.

### Prérequis — Node.js et bun

Vérifie si Node.js est installé :
```bash
node --version
```

Si absent, installe via [mise](https://mise.jdx.dev/) (recommandé) :
```bash
curl https://mise.run | sh
mise install node bun
```

Ou directement :
- Node.js : https://nodejs.org (version LTS)
- bun : `curl -fsSL https://bun.sh/install | bash`

---

### 3a — Notion

**Ce que ça permet :** Claude peut lire tes pages, bases de données, créer des entrées.

#### 1. Créer une intégration Notion

1. Va sur https://www.notion.so/profile/integrations
2. Clique **"New integration"**
3. Donne-lui un nom (ex: "Claude Code")
4. Copie le **Internal Integration Token** (commence par `ntn_`)

#### 2. Partager tes pages avec l'intégration

Pour chaque page ou base de données que Claude doit voir :
1. Ouvre la page dans Notion
2. Clique sur **"..."** en haut à droite → **"Connections"**
3. Ajoute ton intégration "Claude Code"

#### 3. Configurer la variable d'environnement

Ajoute dans ton `~/.zshrc` ou `~/.bashrc` :
```bash
export NOTION_API_TOKEN="ntn_xxxxxxxxxxxxx"
```

Recharge le terminal :
```bash
source ~/.zshrc
```

#### 4. Build le serveur

```bash
cd <chemin-du-plugin>/mcp-servers/mcp-notion-server
npm install && npm run build
```

> **Claude Code** : remplace `<chemin-du-plugin>` par le chemin réel du plugin installé.
> Il est généralement dans `~/.claude/plugins/cache/rodlc-toolkit/`.

#### Vérification

Demande à Claude : *"Liste mes pages Notion"*
→ Tu devrais voir la liste des pages partagées avec l'intégration.

---

### 3b — Gmail

**Ce que ça permet :** Claude peut lire, rechercher et rédiger des emails.

#### 1. Créer un projet Google Cloud

1. Va sur https://console.cloud.google.com/
2. Clique **"New Project"** → donne un nom → **"Create"**
3. Dans le menu de gauche : **"APIs & Services"** → **"Library"**
4. Cherche **"Gmail API"** → clique dessus → **"Enable"**

#### 2. Créer les identifiants OAuth

1. **"APIs & Services"** → **"Credentials"** → **"Create Credentials"**
2. Choisis **"OAuth 2.0 Client IDs"**
3. Type d'application : **"Desktop app"**
4. Nom : "Claude Code Gmail" → **"Create"**
5. Clique **"Download JSON"** → sauvegarde le fichier (ex: `~/gcp-oauth.keys.json`)

#### 3. Configurer l'écran de consentement OAuth

1. **"APIs & Services"** → **"OAuth consent screen"**
2. User Type : **"External"** → **"Create"**
3. Remplis le nom de l'app → sauvegarde
4. Dans **"Test users"** → ajoute ton email Gmail

#### 4. Configurer les variables d'environnement

```bash
export GMAIL_OAUTH_PATH="$HOME/gcp-oauth.keys.json"
export GMAIL_CREDENTIALS_PATH="$HOME/.config/gmail-mcp/credentials.json"
```

Crée le dossier pour les credentials :
```bash
mkdir -p ~/.config/gmail-mcp
```

Ajoute les exports dans `~/.zshrc` et recharge :
```bash
source ~/.zshrc
```

#### 5. Build le serveur

```bash
cd <chemin-du-plugin>/mcp-servers/Gmail-MCP-Server
npm install && npm run build
```

#### 6. Première autorisation

Au premier lancement de Claude Code avec ce MCP, une fenêtre de navigateur s'ouvre
pour authoriser l'accès. Connecte-toi avec ton compte Gmail et accepte.

#### Vérification

Demande à Claude : *"Cherche mes emails non lus d'aujourd'hui"*

---

### 3c — Google Calendar

**Ce que ça permet :** Claude peut voir ton agenda, créer des événements.

#### 1. Activer l'API Calendar

Dans le même projet GCP que Gmail :
1. **"APIs & Services"** → **"Library"**
2. Cherche **"Google Calendar API"** → **"Enable"**

#### 2. Réutiliser les credentials OAuth

Si tu as déjà configuré Gmail, tu peux utiliser le même fichier `gcp-oauth.keys.json`.

#### 3. Variable d'environnement

```bash
export GOOGLE_OAUTH_CREDENTIALS="$HOME/gcp-oauth.keys.json"
```

Ajoute dans `~/.zshrc` et recharge.

#### 4. Build le serveur

```bash
cd <chemin-du-plugin>/mcp-servers/google-calendar-mcp
npm install && npm run build
```

#### Vérification

Demande à Claude : *"Qu'est-ce que j'ai dans mon calendrier cette semaine ?"*

---

### 3d — Memory Service

**Ce que ça permet :** Claude mémorise des informations entre les sessions.

#### 1. Build le serveur

```bash
cd <chemin-du-plugin>/mcp-servers/mcp-memory-service
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

#### 2. Lancer le serveur

Le serveur doit tourner en arrière-plan quand tu utilises Claude Code.

```bash
mcp-memory-service --port 4242
```

Pour le lancer automatiquement au démarrage, ajoute-le à tes services de démarrage
ou utilise un outil comme `pm2` :
```bash
npm install -g pm2
pm2 start "mcp-memory-service --port 4242" --name "claude-memory"
pm2 save
```

#### 3. Variable d'environnement (optionnel)

Si tu utilises un port différent de 4242 :
```bash
export MEMORY_SERVICE_URL="http://127.0.0.1:XXXX/mcp"
```

#### Vérification

Demande à Claude : *"Mémorise que je préfère Python à JavaScript"*
Puis dans une nouvelle session : *"Quel langage est-ce que je préfère ?"*
→ Claude devrait répondre Python.

---

### 3e — Raycast Clipboard (macOS uniquement)

**Ce que ça permet :** Claude accède à l'historique de ton presse-papier via Raycast.

> Ce MCP nécessite [Raycast](https://raycast.com/) installé sur macOS.

#### 1. Build le serveur

```bash
cd <chemin-du-plugin>/mcp-servers/mcp-raycast-clipboard
bun install
```

#### 2. Activer le MCP

Ce MCP est désactivé par défaut. Pour l'activer, modifie `.mcp.json` dans le
dossier du plugin et change `"disabled": true` en `"disabled": false`.

#### Vérification

Demande à Claude : *"Qu'est-ce que j'ai copié récemment ?"*

---

## Vérification globale

> **Claude Code** : guide l'utilisateur à travers ces tests dans l'ordre.

1. **Skills** : `/rodlc-toolkit:diagram simple flowchart A → B → C`
   → Doit afficher un diagramme ASCII

2. **Hook sécurité** : essaie de lancer `eval "echo test"` en bash
   → Doit être bloqué avec "Dynamic eval/exec/source blocked"

3. **MCPs configurés** : teste chaque MCP installé avec une question simple

---

## Dépannage

| Problème | Solution |
|----------|----------|
| Skills pas visibles | `/plugin list` — vérifie que rodlc-toolkit est listé |
| "node: command not found" | Installe Node.js ou vérifie ton PATH |
| "build/index.js not found" | Lance `npm install && npm run build` dans le dossier MCP |
| Notion "unauthorized" | Vérifie le token et que la page est partagée avec l'intégration |
| Gmail "invalid_client" | Vérifie que le fichier gcp-oauth.keys.json est correct |
| Gmail "token expired" | Supprime `~/.config/gmail-mcp/credentials.json` et relance |
| Memory service inaccessible | Vérifie que le serveur tourne : `curl http://127.0.0.1:4242/health` |
| Raycast MCP inactif | Change `"disabled": true` → `false` dans `.mcp.json` |
