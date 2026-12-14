# Synthèse comparative des frameworks backend

**Auteur :** Léo Defossez

Cette synthèse compare cinq stacks backend aux approches très différentes : **Ruby on Rails**, **NestJS**, **Elixir / Phoenix**, **Go / Gin** et **Python / Django**. L'idée est de comparer leur façon de structurer un projet, leur gestion de la base de données, leurs performances et leur mise en production, afin de comprendre les forces et les limites de chacune.

## 1. Tableau récapitulatif

| Critère | Ruby on Rails (Ruby) | NestJS (TypeScript / Node.js) | Phoenix (Elixir) | Gin (Go) | Django (Python) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Paradigme** | Objet, typage dynamique | Orienté objet, modulaire, typage statique | Fonctionnel pur, immuable, typage dynamique fort | Impératif et structuré, typage statique fort compilé | Orienté objet et multi-paradigme, typage dynamique fort (annotations optionnelles) |
| **Philosophie centrale** | Conventions implicites (*Convention over Configuration*) | Architecture explicite, injection de dépendances | Modèle d'acteurs, isolation, tolérance aux pannes (*Let it crash*) | Minimalisme et code explicite (*less is more*, aucune magie ni convention imposée) | « Batteries included » et code explicite (*Explicit is better than implicit*) |
| **Architecture type** | Monolithe MVC classique | API modulaire (Modules, Contrôleurs, Services) | Contextes métier, pipelines Plug, Phoenix LiveView | Micro-framework HTTP (routeur + middlewares) ; architecture en couches (handler, service, repository) libre | Monolithe MVT (Model-View-Template) découpé en applications réutilisables |
| **Gestion de la donnée** | Active Record (couplage modèle/table, risque N+1) | Data Mapper via Prisma / TypeORM (entités découplées) | Ecto (séparation Schema, Changeset de validation et Repo) | Aucune couche imposée : `database/sql`, `sqlc` ou GORM + SQL brut explicite | ORM Django (Active Record pragmatique), migrations versionnées, optimisation explicite (`select_related`, `select_for_update`) |
| **Concurrence & Runtime** | Processus lourds (Puma), verrou global (GVL/GIL) | Event loop mono-thread non-bloquante | Processus légers isolés (~2 Ko) sur VM BEAM préemptive | Goroutines légères (~2 Ko) planifiées (M:N) sur tous les cœurs CPU, canaux (CSP) | Workers multi-processus WSGI (Gunicorn) soumis au GIL, ou ASGI asynchrone (Uvicorn) |
| **Contrôle d'erreurs** | Principalement à l'exécution (dépend des tests) | À la compilation (TypeScript) et via DTOs à l'entrée | Pattern matching, gardes, spécifications Dialyzer | À la compilation (imports/variables inutilisés bloquants) et retour explicite (`error`, `errors.Is`) sans exceptions | À l'exécution (exceptions typées comme `PermissionDenied`, `ProtectedError`), validation via `ModelForm` et tests intégrés |
| **Rendu & Interface** | SSR classique (ERB) ou fragments HTML avec Hotwire | Rendu délégué à une SPA front-end (React, Vue, Angular) | Rendu côté serveur réactif en continu via LiveView | API JSON par défaut, ou SSR sobre via `html/template` (échappement XSS natif, `go:embed`) | SSR natif (Django Templates avec échappement XSS automatique), back-office `/admin/` intégré, ou API REST (DRF) |
| **Mise en route (MVP)** | Rapide : outillage et scaffolding intégrés | Moyenne : boilerplate et structure de départ verbeuse | Correcte : générateurs mix, mais logique fonctionnelle à intégrer | Intermédiaire : serveur prêt en quelques lignes, mais auth, ORM, validation et erreurs HTTP à assembler soi-même | Très rapide : authentification, ORM, migrations, formulaires et interface `/admin/` prêts d'office |
| **Profil de performance** | Faible sur les calculs CPU, suffisant en CRUD standard | Bon débit I/O asynchrone, sensible aux tâches bloquantes | Débit élevé, latences stables, multi-cœurs exploité d'office | Très élevé en CPU et I/O : binaire natif compilé, faible latence et empreinte mémoire réduite | Modéré sur les calculs CPU (interpréteur Python / GIL), solide en CRUD web classique avec requêtes optimisées |
| **Temps réel** | ActionCable (souvent adossé à Redis en production) | Passerelles WebSockets / Socket.io | Natif : Phoenix Channels et PubSub distribué sans broker externe | Goroutines + WebSockets (`gorilla/websocket`) ou SSE ; broker externe (Redis/NATS) requis pour le multi-nœuds | Django Channels (ASGI) adossé à un channel layer externe (Redis) en production |
| **Maturité de l'écosystème** | Ancien, stable, mais dynamique d'adoption en retrait | Standard industriel dominant via npm | Niche technique active, focalisée sur la haute disponibilité | Référence cloud-native / DevOps / microservices ; bibliothèque standard très riche | Très mature et stable (+20 ans), porté par l'écosystème Python (PyPI, data, IA) |
| **Cible privilégiée** | Applications web centrées CRUD, livraisons rapides | Backends d'entreprise, APIs d'envergure, microservices | Systèmes distribués, forte charge concurrente, temps réel | APIs haute performance, microservices légers, services critiques à faibles latences et coûts réduits | Applications métier riches, back-offices rapides, plateformes sécurisées, projets couplés à Python / Data / IA |

## 2. Profils architecturaux

### Ruby on Rails
Rails mise avant tout sur la rapidité de développement en s'appuyant sur le principe "Convention over Configuration" : tant qu'on respecte les conventions de nommage et d'organisation du framework, une grande partie du câblage (routes, associations entre classes et tables, formulaires) se fait automatiquement. Avec les générateurs (`scaffold`) et la structure MVC, on obtient très vite une application fonctionnelle. En revanche, cette "magie" implicite peut rendre le code plus difficile à suivre et à débugger quand le projet grossit.

- **Accès aux données et mémoire :** Active Record simplifie beaucoup les opérations CRUD courantes, mais il est facile de déclencher des requêtes N+1 si on oublie de précharger les relations (`includes`). Côté serveur, chaque worker Ruby consomme assez de mémoire (souvent 150 à 300 Mo), ce qui pèse vite sur les ressources quand le trafic augmente.
- **Front-end intégré avec Hotwire :** Plutôt que d'imposer une SPA JavaScript séparée, Rails met en avant Hotwire (Turbo et Stimulus) pour mettre à jour des fragments de page directement depuis le serveur et limiter la quantité de JS à maintenir.

### NestJS
Contrairement à un framework très libre comme Express, NestJS apporte un cadre strict à Node.js en reprenant les habitudes du monde objet d'entreprise (comme Angular ou Spring). Tout est découpé en modules (`@Module`), contrôleurs (`@Controller`) et services (`@Injectable`), reliés par injection de dépendances. Cette organisation aide à garder un code propre en équipe et facilite les tests unitaires en remplaçant facilement les dépendances par des mocks.

L'association de TypeScript et des DTOs (souvent avec `class-validator`) permet aussi de vérifier les données reçues avant d'entrer dans la logique métier, tout en gardant la documentation Swagger/OpenAPI synchronisée avec le code. Le revers de la médaille, c'est un démarrage assez verbeux : même une petite fonctionnalité demande de créer plusieurs fichiers. Une fois en place, on profite tout de même du modèle asynchrone de Node.js pour gérer beaucoup d'I/O réseau, avec la possibilité de passer d'Express à Fastify si on cherche plus de débit.

### Elixir & Phoenix
Phoenix fonctionne assez différemment des autres frameworks web classiques car il tourne sur la machine virtuelle BEAM (Erlang) :
- **Isolation et tolérance aux pannes :** Les processus Elixir ne partagent pas leur mémoire. Si une requête ou une connexion plante, elle reste isolée et un superviseur la relance automatiquement sans faire tomber le reste du serveur ("Let it crash").
- **Persistance explicite avec Ecto :** À l'inverse d'Active Record, Ecto sépare la structure des données (`Schema`), la validation (`Changeset`) et l'exécution des requêtes (`Repo`). Les validations sont des fonctions pures, ce qui évite les effets de bord ou les requêtes SQL cachées.
- **Temps réel et LiveView :** Comme les processus sont très légers (~2 Ko), un serveur peut garder des dizaines de milliers de connexions ouvertes sans saturer la RAM. Avec Phoenix LiveView, l'état reste côté serveur et seules les modifications d'affichage transitent par WebSocket, ce qui évite souvent d'avoir à monter un front-end JS séparé.

### Go & Gin
À l'opposé des frameworks "tout-en-un" comme Rails ou très encadrés comme NestJS, Gin est un micro-framework HTTP qui mise sur la simplicité et le contrôle explicite. Il fournit surtout un routeur léger et rapide ainsi qu'un système de middlewares (`gin.HandlerFunc`), sans imposer d'architecture particulière : c'est à l'équipe de choisir comment découper son code et gérer ses dépendances. Go ne propose pas non plus d'exceptions ; chaque erreur est retournée comme une valeur classique qu'il faut vérifier explicitement. Le compilateur aide à garder un code propre en bloquant les variables ou imports inutilisés, et `gofmt` impose un formatage identique partout.

- **Contrôle direct des données :** Gin n'impose aucun ORM. On peut écrire du SQL directement (`database/sql`, `sqlc`) ou passer par GORM si besoin, ce qui évite les comportements cachés et limite les risques de requêtes N+1.
- **Bibliothèque standard et déploiement simple :** Beaucoup de besoins de base sont couverts directement par la bibliothèque standard (`net/http`, `html/template`, `testing`). Le projet se compile en un seul binaire natif, rapide à lancer et peu gourmand en mémoire.

### Python & Django
Django est un framework monolithique "batteries included" qui cherche à aller vite tout en restant plus explicite que Rails. Dès le départ, il intègre l'authentification, les sessions, l'ORM, les migrations de base de données, les formulaires (`ModelForm`) et un back-office complet (`/admin/`) généré automatiquement à partir des modèles. Son architecture MVT (Model-View-Template) reste assez lisible et les principales protections web sont activées par défaut : protection CSRF sur les formulaires, échappement HTML contre les failles XSS et requêtes SQL préparées.

Cet ensemble réduit nettement le temps passé sur la plomberie technique pour des applications métier classiques. Il faut tout de même garder quelques limites en tête : le typage dynamique de Python demande une bonne couverture de tests pour sécuriser les évolutions, l'ORM peut provoquer des requêtes N+1 si on ne pense pas à utiliser `select_related` ou `prefetch_related`, et le GIL de Python limite le parallélisme sur les calculs lourds au sein d'un même processus.


## 3. Comparatif technique ciblé

### Modèles de persistance : Active Record, Data Mapper, Ecto, ORM Django et SQL explicite (Go)
La façon d'accéder à la base de données joue beaucoup sur la lisibilité et la maintenance du projet :
- **Rails (Active Record) :** Une classe modèle hérite directement des méthodes de persistance (`user.save`). C'est rapide et agréable pour du CRUD simple, mais on finit facilement avec des modèles très chargés ("fat models") qui mélangent logique métier, validations et requêtes.
- **NestJS (TypeORM / Prisma) :** Les entités décrivent les données, tandis que des repositories ou le client Prisma s'occupent des requêtes. Prisma apporte un typage généré très pratique, mais il faut souvent convertir les objets entre les DTOs de l'API et les modèles de base de données.
- **Elixir (Ecto) :** Les objets ne portent pas d'état caché. Les données circulent sous forme de maps ou de structs dans des pipelines (`|>`). Pour modifier une ligne en base, on passe d'abord par un Changeset qui valide les changements, puis on appelle explicitement `Repo.update/1`.
- **Go / Gin (`database/sql`, `sqlc`, GORM) :** Aucun outil n'est imposé. On peut rester sur des structs simples découplées de la base et écrire du SQL paramétré (ou générer du code typé avec `sqlc`), ou utiliser GORM pour aller plus vite sur du CRUD basique. On perd un peu de confort par rapport à un gros ORM, mais on garde le contrôle exact sur les requêtes envoyées à la base.
- **Django (ORM Django) :** Proche d'Active Record dans sa syntaxe (`models.Model`), mais plus explicite que Rails sur la structure : chaque champ, type et contrainte est défini directement dans le modèle Python, puis traduit en migrations versionnées (`makemigrations` / `migrate`). Les jointures et optimisations se contrôlent via `select_related` et `prefetch_related`.

### Concurrence, ressources machine et coûts d'infrastructure
Chaque runtime réagit différemment quand le nombre d'utilisateurs augmente :
- **Ruby (MRI) :** À cause du verrou global (GVL), un processus Ruby n'exécute qu'un seul thread de calcul à la fois. Pour monter en charge, on multiplie les processus (via Puma), ce qui fait grimper rapidement la consommation de RAM. Les tâches de fond demandent en général une brique dédiée (Sidekiq + Redis).
- **Node.js (NestJS) :** L'event loop gère très bien beaucoup de requêtes en parallèle tant qu'il s'agit d'attente réseau ou base de données. Par contre, un calcul lourd sur le thread principal bloque toutes les autres requêtes de l'instance, ce qui oblige à déporter ces traitements vers des workers séparés.
- **BEAM (Phoenix) :** La VM répartit automatiquement les processus sur tous les cœurs CPU disponibles et partage le temps d'exécution pour éviter qu'une tâche longue ne bloque les autres. Comme la communication entre processus et le PubSub sont intégrés, on peut synchroniser plusieurs serveurs sans forcément ajouter un outil externe comme Redis.
- **Go (Gin) :** Compilé en code natif, Go gère des milliers de goroutines très légères (~2 Ko au départ) réparties sur tous les cœurs CPU, avec un garbage collector conçu pour limiter les pauses. Les calculs CPU et les appels réseau tournent en parallèle sans bloquer le serveur, tout en gardant une empreinte mémoire faible et des temps de réponse très courts.
- **Python (Django) :** Comme Ruby, Python reste soumis au GIL pour les traitements CPU. En production, on lance donc plusieurs workers WSGI (Gunicorn), ce qui augmente la mémoire utilisée, ou un serveur ASGI (Uvicorn/Daphne) pour l'asynchrone et les WebSockets. Les tâches longues en arrière-plan passent généralement par Celery avec Redis ou RabbitMQ.

### Conteneurisation et mise en production
- **Rails :** Les images Docker demandent souvent des outils de compilation pour certaines gems natives en C (comme `nokogiri` ou le driver PostgreSQL), plus un environnement JS si le projet compile des assets front-end.
- **NestJS :** Le déploiement est classique autour de npm : une étape compile le TypeScript dans `dist/`, et un build multi-stage Docker permet de ne garder que le nécessaire en production sans les dépendances de développement.
- **Phoenix :** La commande `mix release` génère un package autonome avec le code compilé et un runtime BEAM minimal. L'image finale n'a pas besoin d'embarquer tout Elixir ni le code source, ce qui donne des conteneurs légers et rapides à démarrer.
- **Go / Gin :** Un build multi-stage Docker (`CGO_ENABLED=0`) produit un seul binaire statique. L'image finale (`alpine` ou `scratch`) ne pèse que quelques dizaines de Mo, démarre presque instantanément et embarque très peu de composants inutiles.
- **Django :** On part généralement d'une image Python légère (`slim`) avec les dépendances isolées, sans build front-end supplémentaire en rendu serveur classique. Le déploiement suit une routine bien connue : collecte des fichiers statiques (`collectstatic`), passage des migrations (`manage.py migrate`) et lancement derrière Gunicorn ou Uvicorn.

### Écosystème et marché de l'emploi
- **Node.js / NestJS :** Écosystème très large porté par TypeScript. Le fait d'utiliser le même langage côté front-end et back-end facilite le recrutement et la polyvalence dans les équipes.
- **Ruby on Rails :** Écosystème mature avec une documentation solide et des solutions éprouvées pour presque tous les besoins web. Il y a toutefois moins d'offres qu'avant sur des projets neufs, la demande portant surtout sur la maintenance et l'évolution d'applications existantes.
- **Elixir / Phoenix :** Marché plus petit mais assez technique. Il y a peu de postes juniors, mais la communauté est stable et appréciée sur les projets avec de fortes contraintes de disponibilité ou de temps réel.
- **Go / Gin :** Très demandé pour le backend, les microservices et tout ce qui touche au cloud (Docker, Kubernetes ou Prometheus sont écrits en Go). Comme la syntaxe est simple et le formatage imposé, la prise en main est rapide et le code reste homogène d'une équipe à l'autre.
- **Python / Django :** Il est très facile de trouver des développeurs grâce à la popularité de Python dans l'industrie, la data et les formations. Django (souvent associé à Django REST Framework) garde une demande régulière sur les applications métier, les startups et les projets liés à la data ou à l'IA.


## 4. Matrice de décision

| Contexte projet | Option recommandée | Principale raison technique |
| :--- | :--- | :--- |
| **Lancement de MVP / Équipe réduite (Full-stack solo)** | **Ruby on Rails** ou **Python & Django** | Rails pour le scaffolding et ses conventions rapides ; Django pour l'auth, les formulaires et `/admin/` prêts d'office avec un code plus explicite. |
| **Application métier avec back-office et sécurité native dès le départ** | **Python & Django** | Interface d'administration générée automatiquement, protections CSRF/XSS/PBKDF2 actives par défaut, ORM rigoureux (migrations, `PROTECT`, transactions). |
| **Application web couplée à de la Data Science, du ML ou de l'IA** | **Python & Django** | Intégration native directe avec l'écosystème Python (pandas, scikit-learn, PyTorch) dans le même backend sans interfaçage inter-langages. |
| **API structurée pour équipe mixte / Backend d'entreprise** | **NestJS** | Typage statique partagé avec le front-end, architecture modulaire imposant un cadre strict. |
| **Système orienté microservices / Écosystème cloud standard** | **NestJS** ou **Go & Gin** | NestJS pour les intégrations rapides en équipe JS/TS ; Go & Gin pour la compacité, les performances brutes et la culture cloud-native. |
| **API haute performance / Traitement CPU et latences critiques** | **Go & Gin** | Binaire natif compilé, goroutines multi-cœurs, faible latence et contrôle direct du SQL sans surcharge ORM. |
| **Code explicite, auditable et sans « magie » framework** | **Go & Gin** | Typage statique simple, gestion explicite des erreurs par valeur, architecture libre et outillage standardisé (`gofmt`, `go test -race`). |
| **Application collaborative en temps réel (chat, live tracking, multi-utilisateurs)** | **Elixir & Phoenix** | Architecture d'acteurs gérant nativement des milliers de connexions persistantes sans broker additionnel. |
| **Interface riche sans complexité d'un framework JS côté client** | **Phoenix (LiveView)** ou **Rails (Hotwire)** | Déport de l'état interactif sur le serveur ; LiveView reste plus fluide sur les flux continus. |
| **Contraintes de ressources machine et maîtrise des coûts serveurs** | **Go & Gin** ou **Elixir & Phoenix** | Empreinte mémoire minimale et binaire statique pour Go ; exploitation optimale du multi-cœur et de la haute concurrence pour Elixir. |


## 5. Conclusion

Au final, cette comparaison montre qu'il ne faut pas chercher à prioriser une technologie par défaut par rapport aux autres. Chaque framework répond à des besoins différents avec ses propres compromis entre rapidité de mise en place, cadre de travail en équipe, performances brutes et gestion du temps réel. Le bon choix dépend avant tout du contexte du projet, de ses contraintes techniques et des compétences disponibles, comme résumé dans la matrice de décision ci-dessus.
