# Auteur
**Léo Defossez**

# Synthèse comparative 
- Ruby on Rails
- NestJS 
- Elixir / Phoenix
- Go / Gin

## 1. Tableau récapitulatif

| Critère | Ruby on Rails (Ruby) | NestJS (TypeScript / Node.js) | Phoenix (Elixir) | Gin (Go) |
| :--- | :--- | :--- | :--- | :--- |
| **Paradigme & Typage** | Objet, typage dynamique | Orienté objet, modulaire, typage statique (TypeScript) | Fonctionnel pur, immuable, typage dynamique fort | Impératif et structuré (composition, interfaces implicites), typage statique fort compilé |
| **Philosophie centrale** | Conventions implicites (*Convention over Configuration*) | Architecture explicite, injection de dépendances | Modèle d'acteurs, isolation, tolérance aux pannes (*Let it crash*) | Minimalisme et code explicite (*less is more*, aucune magie ni convention imposée) |
| **Architecture type** | Monolithe MVC classique | API modulaire (Modules, Contrôleurs, Services) | Contextes métier, pipelines Plug, Phoenix LiveView | Micro-framework HTTP (routeur + middlewares) ; architecture en couches (handler, service, repository) libre |
| **Gestion de la donnée** | Active Record (couplage modèle/table, risque N+1) | Data Mapper via Prisma / TypeORM (entités découplées) | Ecto (séparation Schema, Changeset de validation et Repo) | Aucune couche imposée : `database/sql`, `sqlc` ou GORM + SQL brut explicite |
| **Concurrence & Runtime** | Processus lourds (Puma), verrou global (GVL/GIL) | Event loop mono-thread non-bloquante | Processus légers isolés (~2 Ko) sur VM BEAM préemptive | Goroutines légères (~2 Ko) planifiées (M:N) sur tous les cœurs CPU, canaux (CSP) |
| **Contrôle d'erreurs** | Principalement à l'exécution (dépend des tests) | À la compilation (TypeScript) et via DTOs à l'entrée | Pattern matching, gardes, spécifications Dialyzer | À la compilation (imports/variables inutilisés bloquants) et retour explicite (`error`, `errors.Is`) sans exceptions |
| **Rendu & Interface** | SSR classique (ERB) ou fragments HTML avec Hotwire | Rendu délégué à une SPA front-end (React, Vue, Angular) | Rendu côté serveur réactif en continu via LiveView | API JSON par défaut, ou SSR sobre via `html/template` (échappement XSS natif, `go:embed`) |
| **Mise en route (MVP)** | Rapide : outillage et scaffolding intégrés | Moyenne : boilerplate et structure de départ verbeuse | Correcte : générateurs mix, mais logique fonctionnelle à intégrer | Intermédiaire : serveur prêt en quelques lignes, mais auth, ORM, validation et erreurs HTTP à assembler soi-même |
| **Profil de performance** | Faible sur les calculs CPU, suffisant en CRUD standard | Bon débit I/O asynchrone, sensible aux tâches bloquantes | Débit élevé, latences stables, multi-cœurs exploité d'office | Très élevé en CPU et I/O : binaire natif compilé, faible latence et empreinte mémoire réduite |
| **Temps réel** | ActionCable (souvent adossé à Redis en production) | Passerelles WebSockets / Socket.io | Natif : Phoenix Channels et PubSub distribué sans broker externe | Goroutines + WebSockets (`gorilla/websocket`) ou SSE ; broker externe (Redis/NATS) requis pour le multi-nœuds |
| **Maturité de l'écosystème** | Ancien, stable, mais dynamique d'adoption en retrait | Standard industriel dominant via npm | Niche technique active, focalisée sur la haute disponibilité | Référence cloud-native / DevOps / microservices ; bibliothèque standard très riche |
| **Cible privilégiée** | Applications web centrées CRUD, livraisons rapides | Backends d'entreprise, APIs d'envergure, microservices | Systèmes distribués, forte charge concurrente, temps réel | APIs haute performance, microservices légers, services critiques à faibles latences et coûts réduits |

## 2. Profils architecturaux

### Ruby on Rails 
Rails repose sur un postulat clair : maximiser la vitesse d'écriture en masquant la machinerie sous des conventions de nommage et d'organisation (*Convention over Configuration*). En contrepartie, ce fonctionnement implique des choix précis :
- **Productivité initiale vs visibilité :** Les générateurs (`scaffold`) et la structure MVC créent une application fonctionnelle en peu de commandes. Cependant, la magie implicite (associations automatiques entre classes et tables, métaprogrammation Ruby) complique le traçage des flux quand le projet prend de l'ampleur.
- **Accès aux données et performances :** Le patron Active Record simplifie les requêtes simples mais induit facilement des requêtes $N+1$ si le développeur n'explicite pas les chargements liés (`includes`). La mémoire occupée par les workers Ruby (souvent 150 à 300 Mo par processus) limite le passage à l'échelle vertical sans ajouter de machines.
- **Approche du front-end :** Plutôt que de basculer vers une SPA externe, Rails pousse aujourd'hui Hotwire (Turbo et Stimulus) pour injecter des morceaux de DOM directement depuis le serveur, limitant le volume de JavaScript à maintenir.

### NestJS 
Face à l'absence de conventions fortes d'un framework minimaliste comme Express, NestJS applique les patrons du monde orienté objet d'entreprise (Spring, Angular) à l'environnement JavaScript :
- **Encadrement strict et maintenabilité :** L'organisation en modules (`@Module`), contrôleurs (`@Controller`) et services (`@Injectable`) impose une séparation nette des responsabilités. L'injection de dépendances simplifie le découplage et permet de remplacer n'importe quelle dépendance lors des tests (par exemple via des mocks).
- **Intégrité des entrées via TypeScript et DTOs :** La combinaison des interfaces TypeScript avec `class-validator` permet de filtrer, transformer et rejeter les payloads HTTP mal formés avant l'exécution du code métier. La génération de spécifications Swagger/OpenAPI se fait de manière synchronisée avec le code.
- **Lourdeur initiale vs I/O non-bloquant :** Le démarrage est verbeux : la moindre fonctionnalité demande plusieurs fichiers et classes. En revanche, le modèle asynchrone de Node.js reste très adapté aux flux d'I/O réseau, avec la possibilité de basculer le moteur sous-jacent d'Express vers Fastify pour gagner en débit.

### Elixir & Phoenix
Phoenix prend le contre-pied des architectures web traditionnelles en s'appuyant sur la machine virtuelle BEAM (Erlang) :
- **Isolation stricte et tolérance aux pannes :** Contrairement aux modèles avec état mutable partagé, les processus Elixir ne partagent aucune mémoire. Un crash survenu lors d'une requête ou d'une connexion WebSocket est isolé et géré par un superviseur qui relance le processus sans impacter le reste du serveur (*Let it crash*).
- **Persistance découplée avec Ecto :** Ecto refuse le modèle Active Record. Il sépare la validation des données (`Changeset`), la structure en mémoire (`Schema`) et l'exécution SQL (`Repo`). Les validations sont des fonctions pures : il n'y a pas d'effets de bord cachés ni de requêtes déclenchées silencieusement par l'accès à une propriété.
- **Gestion du temps réel et LiveView :** La légèreté des processus (~2 Ko chacun) permet de maintenir des dizaines de milliers de connexions ouvertes sans saturer la RAM. Avec Phoenix LiveView, le serveur maintient l'état dans un processus dédié et pousse uniquement les différences de rendu dans le DOM via WebSocket, rendant superflue la mise en place d'une SPA JS pour la majorité des fonctionnalités interactives.

### Go & Gin
À l'opposé des frameworks « tout-en-un » comme Rails ou structurants comme NestJS, Gin est un micro-framework HTTP qui privilégie le contrôle explicite et la sobriété :
- **Minimalisme et responsabilités explicites :** Gin se concentre sur un routeur haute performance (arbre radix) et une chaîne de middlewares (`gin.HandlerFunc`). Il n'impose aucune architecture — organiser l'application en couches (`http`, `service`, `repository`, `domain`) et injecter les dépendances manuellement relève du choix de l'équipe. De même, Go ne possède pas d'exceptions : chaque erreur métier remontée du service est une valeur ordinaire testée via `errors.Is` et traduite explicitement en code HTTP (`404`, `403`, `409`, `500`) dans le handler.
- **Rigueur à la compilation et maîtrise du SQL :** Le compilateur Go rejette tout import ou variable inutilisée et impose un formatage uniforme (`gofmt`). Comme Gin ne fournit aucune couche de persistance, les requêtes d'agrégation s'écrivent directement en SQL paramétré (par exemple via GORM + `Raw` ou `database/sql`), ce qui élimine les comportements implicites, limite les risques de requêtes $N+1$ et laisse la maîtrise complète des types SQL (`BIGINT` pour les montants en centimes) et des transactions.
- **Bibliothèque standard, observabilité et simplicité de déploiement :** Une grande partie de l'application repose sur la bibliothèque standard (`net/http`, `html/template`, `log/slog`, `embed`, `testing` avec détecteur de race `-race`). Les templates HTML, assets statiques et migrations SQL (`golang-migrate`) peuvent être embarqués dans le binaire, tandis que l'instrumentation Prometheus s'intègre via un middleware léger (en indexant sur le motif de route `c.FullPath()` plutôt que l'URL réelle pour éviter l'explosion de cardinalité).


## 3. Comparatif technique ciblé

### Modèles de persistance : Active Record, Data Mapper, Ecto et SQL explicite (Go)
Le choix de l'ORM influe directement sur la lisibilité et la maintenance à moyen terme :
- **Rails (Active Record) :** Une entité hérite de la classe de base et intègre sa propre persistance (`user.save`). C'est lisible et rapide à écrire pour du CRUD, mais cela mène fréquemment à des modèles surchargés (*fat models*) où la logique métier, la validation et les requêtes SQL sont entremêlées.
- **NestJS (TypeORM / Prisma) :** Les entités définissent la structure, tandis que les repositories ou le client Prisma gèrent l'accès aux données. Le typage généré par Prisma offre une sécurité appréciable sur les requêtes, au prix de conversions régulières entre DTOs HTTP et entités de persistance.
- **Elixir (Ecto) :** Aucun état n'est porté par l'objet. Les données transitent sous forme de maps ou de structs simples à travers des pipelines (`|>`). Pour modifier une ligne, on passe par un Changeset qui trace explicitement les modifications et les erreurs de validation avant d'appeler explicitement le module d'accès aux données (`Repo.update/1`).
- **Go / Gin (GORM + SQL brut / `database/sql`) :** Aucune couche d'accès aux données n'est imposée. Les structures du domaine restent découplées de la base, et les repositories combinent facilement des opérations CRUD simples avec du SQL brut paramétré pour les jointures, agrégations (`SUM(...)::BIGINT`), lots (`CreateInBatches`) et transactions explicites. On perd le confort des requêtes chaînées automatiques, mais PostgreSQL exécute exactement ce qui est écrit.

### Concurrence, ressources machine et coûts d'infrastructure
Chaque runtime répond différemment aux montées en charge :
- **Ruby (MRI) :** Limité par le verrou global d'interpréteur (GVL), un worker Rails n'exécute qu'un thread Ruby à la fois pour le calcul. La montée en charge se fait en multipliant les processus système (via Puma), ce qui entraîne une consommation mémoire linéaire élevée. Les tâches d'arrière-plan imposent l'ajout d'une infrastructure dédiée (Sidekiq et Redis).
- **Node.js (NestJS) :** L'event loop traite efficacement un grand volume de requêtes concurrentes tant qu'elles attendent des réponses I/O (base de données, réseau). Cependant, toute opération lourde sur le thread principal bloque l'ensemble des requêtes de l'instance, ce qui oblige à découper les calculs ou à délester vers des workers dédiés.
- **BEAM (Phoenix) :** La VM planifie préemptivement ses processus sur l'ensemble des cœurs physiques disponibles. Les opérations longues sont découpées en réductions pour ne jamais affamer les autres processus. Les communications inter-processus et le PubSub étant natifs, il est possible de synchroniser plusieurs nœuds d'un cluster directement en réseau sans installer systématiquement un broker comme Redis.
- **Go (Gin) :** Compilé en code machine natif, le runtime Go ordonnance des milliers de goroutines légères (~2 Ko de pile initiale) sur tous les cœurs CPU via un scheduler M:N, avec un ramasse-miettes optimisé pour de très faibles pauses. Les calculs CPU et les appels I/O sont traités en parallèle sans bloquer le serveur, avec une consommation RAM très faible (quelques dizaines de Mo) et des temps de réponse de l'ordre de quelques millisecondes.

### Conteneurisation et mise en production
- **Rails :** Les images Docker nécessitent souvent des outils de compilation pour builder les dépendances natives (gems en C comme `nokogiri` ou le driver PostgreSQL) ainsi qu'un runtime Node ou un compilateur d'assets si le projet utilise un bundler JS.
- **NestJS :** Le pipeline est standardisé via npm. Un build TypeScript génère les fichiers dans `dist/`, et une étape de build multi-stage Docker permet d'obtenir une image de production sans les dépendances de développement.
- **Phoenix :** L'outil `mix release` génère une archive autonome contenant le bytecode compilé et le runtime BEAM minimal. L'image finale n'a pas besoin d'embarquer Elixir ni le code source, ce qui donne des conteneurs légers et rapides à instancier.
- **Go / Gin :** Un build multi-stage Docker (`CGO_ENABLED=0`, `-ldflags="-s -w"`) produit un unique binaire statique autonome contenant l'application, ses templates et ses migrations (`go:embed`). L'image finale (`alpine` minimale avec `ca-certificates` ou `scratch`) ne pèse que quelques dizaines de Mo, démarre quasi instantanément et présente une surface d'attaque très réduite.

### Écosystème et marché de l'emploi
- **Node.js / NestJS :** Écosystème ultra-dominant porté par TypeScript. La mutualisation des compétences entre front-end et back-end en fait une valeur sûre pour le recrutement et l'intégration dans des équipes existantes.
- **Ruby on Rails :** Écosystème mature, bénéficiant d'une documentation complète et de solutions éprouvées sur la majorité des problèmes web. Le volume d'offres s'est toutefois réduit par rapport aux années précédentes, se concentrant sur la maintenance et l'évolution de bases de code établies.
- **Elixir / Phoenix :** Marché plus restreint mais à forte technicité. Très peu de développeurs juniors sur le marché, mais une communauté stable qui fidélise les profils expérimentés travaillant sur des contraintes de haute disponibilité.
- **Go / Gin :** Forte demande sur le backend, les microservices, la fintech et l'écosystème cloud-native (Docker, Kubernetes, Prometheus sont écrits en Go). La simplicité syntaxique du langage et son formatage unique rendent la montée en compétence rapide et les bases de code très homogènes entre équipes.


## 4. Matrice de décision

| Contexte projet | Option recommandée | Principale raison technique |
| :--- | :--- | :--- |
| **Lancement de MVP / Équipe réduite (Full-stack solo)** | **Ruby on Rails** | Réduction maximale du code d'infrastructure grâce aux générateurs et conventions intégrées. |
| **API structurée pour équipe mixte / Backend d'entreprise** | **NestJS** | Typage statique partagé avec le front-end, architecture modulaire imposant un cadre strict. |
| **Système orienté microservices / Écosystème cloud standard** | **NestJS** ou **Go & Gin** | NestJS pour les intégrations rapides en équipe JS/TS ; Go & Gin pour la compacité, les performances brutes et la culture cloud-native. |
| **API haute performance / Traitement CPU et latences critiques** | **Go & Gin** | Binaire natif compilé, goroutines multi-cœurs, faible latence et contrôle direct du SQL sans surcharge ORM. |
| **Code explicite, auditable et sans « magie » framework** | **Go & Gin** | Typage statique simple, gestion explicite des erreurs par valeur, architecture libre et outillage standardisé (`gofmt`, `go test -race`). |
| **Application collaborative en temps réel (chat, live tracking, multi-utilisateurs)** | **Elixir & Phoenix** | Architecture d'acteurs gérant nativement des milliers de connexions persistantes sans broker additionnel. |
| **Interface riche sans complexité d'un framework JS côté client** | **Phoenix (LiveView)** ou **Rails (Hotwire)** | Déport de l'état interactif sur le serveur ; LiveView reste plus fluide sur les flux continus. |
| **Contraintes de ressources machine et maîtrise des coûts serveurs** | **Go & Gin** ou **Elixir & Phoenix** | Empreinte mémoire minimale et binaire statique pour Go ; exploitation optimale du multi-cœur et de la haute concurrence pour Elixir. |
