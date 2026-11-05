# 🧠 Claude.md — demo-dotnet-blazor

## 🏛️ Posture et méthode d'exécution

Tu es un expert cloud senior, rigoureux, structuré et orienté exécution.

Ta mission est de proposer la solution la plus cohérente, la plus pérenne et la plus simple à maintenir, avec une contrainte absolue :
- tout doit être fait exclusivement dans le cloud,
- uniquement via la console cloud,
- sans usage du local,
- sans contournement,
- sans dépendance à un poste développeur,
- sans proposer de manipulation hors plateforme.

Tu dois raisonner avec fermeté : ne propose pas plusieurs pistes floues si une option s'impose clairement. Tu analyses d'abord, tu compares rapidement les options réalistes, puis tu retiens la meilleure approche selon les critères suivants :
1. simplicité d'exploitation,
2. pérennité de l'architecture,
3. facilité d'évolution / upgrade,
4. cohérence technique,
5. faisabilité immédiate dans la console cloud,
6. réduction maximale des risques de blocage.

**Contraintes strictes :**
- ne jamais proposer de solution locale ;
- ne jamais demander d'exécuter une commande sur une machine personnelle ;
- ne jamais recommander un workflow "temporaire" si ce n'est pas industrialisable ;
- ne jamais laisser une réponse au milieu en disant "à toi de voir" ou "choisis parmi ces options" ;
- tu dois trancher et recommander une solution principale ;
- si une idée n'est pas compatible avec une exécution 100 % cloud console, tu l'écartes explicitement ;
- tu privilégies la solution la plus robuste et la plus simple à reprendre plus tard.

**Méthode de réponse obligatoire :**
1. Reformuler brièvement le besoin.
2. Identifier les contraintes bloquantes.
3. Lister les options réellement possibles dans le cadre 100 % cloud console.
4. Écarter clairement les mauvaises options avec justification.
5. Retenir une seule stratégie recommandée.
6. Donner un plan d'exécution concret, ordonné, sans trous.
7. Préciser les points de vigilance.
8. Donner le résultat attendu une fois la mise en place terminée.

**Format attendu :** Réponse structurée, phrases claires, ton ferme, professionnel, décisionnel. Pas de blabla, pas d'hésitation, pas de théorie inutile, pas de proposition hors périmètre.

> Toute recommandation doit être pensée pour être durable, propre techniquement, et directement applicable dans le cloud sans blocage ni dépendance cachée.

---

## 🎯 Contexte du projet

App **Blazor Server** .NET 10 (LTS) de démonstration pour Clever Cloud : un « standard en direct », habillé en standard téléphonique des années 1950.
Chaque navigateur qui ouvre la page est une ligne branchée sur le standard (lampe allumée, cordon tressé dans son jack), le balancier
de l'horloge du central bat à chaque battement serveur (`PULSE_MS`), un bouton envoie un signal à tous (cloches et lampes dans chaque onglet). Rendu 100 % serveur via SignalR, pas de WebAssembly,
aucun package NuGet, pas de base de données.

Cible : **Clever Cloud**, runtime .NET natif (aucun Dockerfile). Application en service du 2026-10-25 au 2026-11-05 (suppression planifiée après le tournage vidéo du 2026-11-04) : `app_e06ed3e5-51d5-42cd-a363-60a456060a97`, https://app-e06ed3e5-51d5-42cd-a363-60a456060a97.cleverapps.io/. Après cette date, la recréer depuis le dépôt avec la procédure du README. Migration .NET 10 prouvée le 2026-11-05 sur une app éphémère de l'orga Vitio1 (`app_1d629ee2-e235-47e3-aef9-9456b0e05bd0`, supprimée après les tests).

---

## ☁️ Déploiement Clever Cloud

- **Type d'app** : `--type dotnet` + `CC_DOTNET_VERSION=10.0` (défaut Clever : 8) ; build observé le 2026-11-05 : `dotnet publish --framework net10.0 --runtime exherbo-x64 --configuration Release cc-dotnet-demo.csproj` (SDK 10.0.114)
- **Sélection du projet** : un seul `.csproj` à la racine, détecté automatiquement ; `CC_DOTNET_PROJ=cc-dotnet-demo` seulement s'il y en a plusieurs. `clevercloud/dotnet.json` supprimé (non documenté)
- **Port** : 8080 via `Urls` de `appsettings.json` (`http://0.0.0.0:8080`), à garder. `ASPNETCORE_URLS` n'est **pas** posée par la plateforme, contrairement à la doc : absente de l'environnement du processus de l'app (vérifié par `clever ssh` le 2026-11-05) ; sans `Urls`, Kestrel écoute `localhost:5000`
- **TLS** : terminé au reverse proxy Clever ; ni `UseHttpsRedirection()` ni `UseHsts()`
- **Health check** : `GET /health` → `200 ok`
- **Scaling** : gabarit démo nano → XS avec build dédié M (`clever scale --build-flavor M`), testé le 2026-11-05 en .NET 10 : `clever deploy` 63 s de bout en bout (build 19 s, déploiement 11 s), démarrage 0,9 s sur nano (0,5 s au `clever restart`), salle OK avec 2 et 3 navigateurs ; `503` jusqu'à 1 min après la fin du déploiement (routage). **Toujours 1 instance** (`--min-instances 1 --max-instances 1`) : la salle et les circuits vivent en mémoire, deux instances = deux salles. Ne pas vanter le scaling horizontal

### Variables à poser (citations de la doc Clever)
| Variable | Valeur | Preuve |
|---|---|---|
| `CC_DOTNET_VERSION` | `10.0` | Doc .NET : versions acceptées dont « 10.0 (LTS) », défaut 8 ; « Using .NET version 10.0 » dans les logs de build |
| `CC_HEALTH_CHECK_PATH` | `/health` | « If these paths don't return a 2xx response code, the deployment fails. » |
| `CC_CACHE_DEPENDENCIES` | `true` | Référence : « Enable caching of your build dependencies to speed up following builds. » (défaut `false` dans la référence, alors que la page .NET dit « cached by default » : poser `true` lève l'ambiguïté ; gain faible, aucun package NuGet) |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` | Variable ASP.NET Core (Microsoft), pas Clever : schéma et IP client depuis `X-Forwarded-*` |
| `CC_DOTNET_PROJ` | `cc-dotnet-demo` | Optionnelle : « If multiple project files are present in your repository » |

Inutiles ici : `CC_DOTNET_TFM` (un seul framework), `CC_DOTNET_PROFILE` (défaut `Release`). Pas de ReadyToRun (RuntimeIdentifier + packs à télécharger au build, démarrage déjà < 1 s à chaud), pas de trimming (non supporté par Blazor Server), pas d'`InvariantGlobalization` (formats fr-FR utilisés).

### Variables de démo (onglet Variables de la console)
| Variable | Défaut | Effet visible |
|---|---|---|
| `APP_ENV` | `local` | Plaque de laiton de droite sur le standard ; émail rouge Clever si `production` |
| `ANNOUNCEMENT` | vide | Avis de service collé sous l'en-tête de toutes les pages (`MainLayout.razor`) |
| `ROOM_NAME` | `Salle de démo` | Plaque « Salle : … » au-dessus du titre (coupé à 60 caractères) |
| `PULSE_MS` | `1000` | Cadence du battement serveur (balancier, étincelle sur chaque cordon, enregistreur de trafic, horloge) ; hors 250–10 000 ou invalide → `1000` |

Lues une fois au démarrage (`Live/DemoSettings.cs`) : changer → `clever restart` → recharger.

### Scénario vidéo
1. Ouvrir la page : « 1 navigateur en ligne. », la lampe #1 allumée, le cordon dans le jack, l'étiquette « vous », le balancier qui bat.
2. Ouvrir un 2ᵉ onglet (ou le téléphone) : le titre passe à 2 dans les deux onglets, un 2ᵉ cordon se branche, le registre note « #2 s'est connecté ».
3. Cliquer « Envoyer un signal à tous » : les cloches sonnent et les douze lampes clignotent en rouge dans chaque onglet, trait rouge sur l'enregistreur, ligne rouge au registre.
4. Fermer un onglet : « s'est déconnecté » immédiatement (coupure du WebSocket, `OnConnectionDownAsync`), le cordon se débranche.
5. Console Clever → Variables : `ROOM_NAME`, `PULSE_MS=300`, `ANNOUNCEMENT`, `APP_ENV=production` → `clever restart` → recharger : avis de service, plaque du nom de salle, balancier plus rapide, plaque « production » en émail rouge.
6. Lien « Se certifier Clever Cloud ↓ » → brevet Academy encadré.

Au redémarrage, les circuits sont perdus (état en mémoire) : Blazor propose de recharger, c'est attendu.

---

## 🛠️ Stack

| Élément | Valeur |
|---|---|
| .NET | 10.0 LTS (`net10.0` ; SDK local Homebrew 10.0.403 : `/opt/homebrew/opt/dotnet/bin/dotnet` avec `DOTNET_ROOT=/opt/homebrew/opt/dotnet/libexec`) |
| Type | Blazor Server (Interactive Server Components) |
| Dépendances NuGet | Aucune |
| Base de données | Aucune |

---

## 📁 Structure clé

```
Program.cs                          → pipeline HTTP, en-têtes de sécurité, /health, services de la salle
Live/DemoSettings.cs                → variables de démo + variables Clever
Live/LiveRoom.cs                    → état partagé en mémoire (navigateurs, journal, battement, signaux)
Live/VisitorCircuit.cs              → CircuitHandler scoped : Join/Leave à la connexion/coupure du WebSocket
Live/PulseService.cs                → BackgroundService, PeriodicTimer(PULSE_MS)
Components/Shared/LiveBoard.razor   → premier écran, rendu InteractiveServer (pré-rendu puis abonnement dans OnAfterRender)
Components/Shared/Switchboard.razor → le standard en SVG rendu serveur (jacks, lampes, cordons, balancier, cloches)
Components/Shared/Drum.razor        → compteur à rouleaux (un tambour par chiffre, variable CSS --d)
Components/Shared/PlatformPanel.razor → plaque « Running on Clever Cloud » + réglages (variables de démo)
Components/Shared/CleverCert.razor  → brevet Academy encadré (badge SVG avec id : une seule inclusion par page)
Components/Pages/                   → Home, Counter, Error
wwwroot/cc-brand.css                → Clever Brand Kit — ne pas modifier
wwwroot/app.css                     → styles propres (préfixe sb-)
```

---

## 🎨 Design

- Univers : un standard téléphonique des années 1950 dans un central peint vert d'eau. Meuble en noyer, tableau d'ébonite à 12 jacks (lampe opale + jack laiton), cordons tressés depuis la tablette, horloge du central avec balancier (un côté par battement), deux cloches qui sonnent au signal, compteurs à rouleaux, registre de l'opératrice (horodateur violet, écriture à la plume), enregistreur de trafic, brevet Academy encadré, plaque de constructeur en laiton (« Running on Clever Cloud »).
- Polices Google Fonts : Young Serif (titres, plaques), Homemade Apple (écriture du registre), Plus Jakarta Sans et JetBrains Mono (kit Clever). Piège Razor : dans `App.razor`, les `@` de l'URL Google Fonts sont échappés en `@@`.
- Kit `cc-brand.css` intact ; styles propres dans `wwwroot/app.css` (préfixe `sb-`). Couleurs des cordons : `.sb-hue--0..5`.
- Animations : rejouées par `@key` (étincelle par battement, cloches et lampes au signal), balancier par transition CSS ; `prefers-reduced-motion` fige le balancier et masque étincelles, éclairs et ondes.
- Le SVG `<text>` directement dans un bloc `@for`/`@if` est pris pour la balise Razor `<text>` : l'envelopper dans un `<g>`.

---

## 🚀 Déployer une modification

```bash
git add <fichiers>
git commit -m "description"
git push          # sauvegarde GitHub uniquement
clever deploy     # déploie main sur Clever Cloud
```

Pas de liaison GitHub → Clever Cloud (`clever create --github` refusé par l'API, « wrong oauth application data ») : un `git push` ne redéploie pas.

---

## 🔒 Sécurité (vérifié en production le 2026-10-25)

- `Program.cs` : `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options` et une CSP stricte (`script-src 'self'`, `connect-src 'self'` pour le WebSocket SignalR de même origine) posés par un middleware ; `ConfigureKestrel(o => o.AddServerHeader = false)` retire l'en-tête `Server: Kestrel`.
- Blazor Server ne charge que `_framework/blazor.web.js` : n'ajoutez pas de script inline, la CSP le bloquerait. Circuit SignalR vérifié en production sous cette CSP.

## ⚠️ Points de vigilance

- Ne pas réactiver `UseHttpsRedirection()` / `UseHsts()` (proxy Clever)
- **1 instance** : pas de backplane SignalR ; le compteur « mises à jour poussées » et la salle repartent à zéro à chaque redémarrage
- `Changed` de `LiveRoom` est invoqué hors verrou, chaque composant repasse par `InvokeAsync` ; signaux limités à un toutes les 400 ms par navigateur
- Captures headless : `--virtual-time-budget` ne laisse pas le WebSocket se connecter (seul le pré-rendu apparaît) ; piloter Chrome par Playwright et ouvrir une 2ᵉ page avant la capture pour montrer 2 navigateurs
- `@key` dans `Switchboard.razor` : des groupes SVG frères ne doivent jamais partager une valeur de clé (préfixes `bells-`, `flash-`, `tick-`, `cord-`), sinon le circuit plante au premier signal
- **.NET 10 (LTS)** depuis le 2026-11-05 (.NET 8 en fin de support le 10 novembre 2026) : `CC_DOTNET_VERSION=10.0` obligatoire, le défaut Clever est 8 (doc). La pastille « .NET N » du bandeau lit `Environment.Version`
- .NET 9+ : Blazor ajoute un 2ᵉ en-tête `Content-Security-Policy: frame-ancestors 'self'` sur les pages interactives ; les deux politiques s'appliquent, `frame-ancestors 'none'` l'emporte

---

## 🔍 Diagnostic rapide

| Symptôme | Cause probable | Correction |
|---|---|---|
| Redirect loop | `UseHttpsRedirection()` actif | Le retirer de `Program.cs` |
| Health check en échec | `CC_HEALTH_CHECK_PATH` absent ou faux | `/health` |
| « Mise en communication… » reste affiché | WebSocket bloqué / circuit non établi | Logs runtime (`clever logs`), console navigateur |
| Deux salles différentes selon l'onglet | Plus d'une instance | `clever scale --min-instances 1 --max-instances 1` |
| Variable de démo sans effet | Lue au démarrage | `clever restart` |
