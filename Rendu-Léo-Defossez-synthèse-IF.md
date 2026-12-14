# Comparatif de cinq frameworks backend

**Auteur :** Léo Defossez

Ce document résume et compare cinq stacks backend : **Ruby on Rails**, **NestJS**, **Elixir / Phoenix**, **Go / Gin** et **Python / Django**. L'objectif est de voir comment chacune aborde l'architecture d'un projet, l'accès aux données, les performances, le déploiement et l'arrivée de l'IA générative, pour mieux identifier dans quels cas les utiliser.

## 1. Tableau récapitulatif

| Critère | Ruby on Rails | NestJS | Elixir / Phoenix | Go / Gin | Python / Django |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Langage & typage** | Ruby, objet, typage dynamique | TypeScript (Node.js), objet, typage statique | Elixir, fonctionnel, immuable, typage dynamique fort | Go, compilé, typage statique fort | Python, multi-paradigme, typage dynamique (annotations optionnelles) |
| **Philosophie** | "Convention over Configuration" | Architecture stricte, injection de dépendances | Isolation et tolérance aux pannes ("Let it crash") | Minimalisme et code explicite | "Batteries included", plus explicite que Rails |
| **Architecture** | Monolithe MVC | API modulaire (Modules, Contrôleurs, Services) | Contextes métier, pipelines Plug, LiveView | Micro-framework (routeur + middlewares), organisation libre | Monolithe MVT découpé en applications |
| **Accès aux données** | Active Record | Prisma / TypeORM (Data Mapper) | Ecto (Schema, Changeset, Repo) | Libre (`database/sql`, `sqlc`, GORM) | ORM Django intégré + migrations |
| **Exécution & concurrence** | Multi-processus (Puma), verrou global (GVL) | Event loop mono-thread asynchrone | Processus légers sur VM BEAM (multi-cœur) | Goroutines légères (multi-cœur) et canaux | Multi-processus WSGI (Gunicorn) + GIL, ou ASGI (Uvicorn) |
| **Gestion des erreurs** | À l'exécution (repose sur les tests) | Compilation TypeScript + validation DTO | Pattern matching, gardes, Dialyzer | Compilation stricte + retour d'erreur explicite (`error`) | À l'exécution (exceptions) + validation par formulaires |
| **Rendu / Front-end** | SSR (ERB) ou Hotwire | API pour SPA (React, Vue, Angular) | SSR réactif via LiveView | API JSON par défaut, ou `html/template` | SSR (Templates Django), `/admin/` intégré, ou API (DRF) |
| **Démarrage (MVP)** | Très rapide (générateurs) | Moyen (beaucoup de fichiers au départ) | Correct, demande de prendre le pli fonctionnel | Moyen (tout est à assembler autour du routeur) | Très rapide (auth, ORM et `/admin/` inclus) |
| **Performances** | Modérées en CPU, suffisantes en CRUD | Bonnes en I/O réseau, sensibles au CPU | Bon débit et latences stables sous charge | Très élevées en CPU et I/O, peu de RAM | Modérées en CPU (GIL), bonnes en web classique |
| **Temps réel** | ActionCable (souvent avec Redis) | WebSockets / Socket.io | Natif (Channels et PubSub intégrés) | Goroutines + WebSockets/SSE (broker externe en cluster) | Django Channels (ASGI + Redis) |
| **Écosystème** | Mature, moins utilisé sur les projets neufs | Très large (npm / TypeScript) | Plus restreint mais stable et spécialisé | Très présent en backend, DevOps et cloud | Très mature, lien direct avec la data et l'IA |

## 2. Présentation des frameworks

### Ruby on Rails
Rails est pensé pour aller vite en réduisant au maximum la configuration manuelle : si on suit les conventions de nommage du framework, une grande partie du projet (routes, formulaires, lien entre classes et tables) se met en place presque toute seule grâce aux générateurs (`scaffold`) et au modèle MVC. Ce qui est très efficace pour sortir une première version rapidement. En contrepartie, cette "magie" implicite rend parfois le code plus dur à suivre et à débugger quand l'application grossit.

Côté front-end, Rails pousse aujourd'hui Hotwire (Turbo et Stimulus) pour envoyer directement des morceaux de HTML depuis le serveur et éviter de devoir maintenir une grosse application JavaScript à côté.

### NestJS
NestJS impose une structure stricte dans l'écosystème Node.js, proche de ce qu'on retrouve en Angular ou en Spring. Le code est découpé en modules (`@Module`), contrôleurs (`@Controller`) et services (`@Injectable`), reliés par injection de dépendances. Ce cadre est pratique pour travailler à plusieurs sur un gros projet et pour écrire des tests unitaires en remplaçant facilement les dépendances par des mocks.

Avec TypeScript et des DTOs validés par `class-validator`, les données entrantes sont filtrées avant d'arriver dans la logique métier, et la doc Swagger/OpenAPI reste alignée avec le code. Le point négatif, c'est la lourdeur au démarrage : même une fonctionnalité simple demande de créer plusieurs fichiers. Il est toutefois possible de remplacer Express par Fastify sous le capot si on a besoin de meilleurs débits.

### Elixir / Phoenix
Phoenix se démarque des frameworks web classiques, car il s'appuie sur la machine virtuelle BEAM (Erlang) et sur la programmation fonctionnelle :
- **Tolérance aux pannes :** les processus Elixir sont complètement isolés les uns des autres. Si une requête plante, un superviseur la relance sans impacter les autres utilisateurs (philosophie "Let it crash").
- **Un autre réflexe de code :** pas d'objets mutables, les données passent par des fonctions pures et des pipelines (`|>`). La prise en main demande un temps d'adaptation quand on vient de l'orienté objet.
- **LiveView :** le serveur garde l'état de la page et n'envoie que les différences HTML via WebSocket, ce qui permet de faire des interfaces interactives sans monter un front-end JS séparé.

### Go / Gin
Gin prend le parti inverse des frameworks tout-en-un : c'est un micro-framework HTTP très sobre, centré sur un routeur rapide et une chaîne de middlewares (`gin.HandlerFunc`). Il n'impose aucune architecture particulière, donc chaque équipe organise ses dossiers et ses dépendances comme elle l'entend.

Cette philosophie colle bien au langage Go lui-même : pas d'exceptions (les erreurs sont retournées comme des valeurs classiques à tester), un compilateur qui bloque dès qu'une variable ou un import ne sert pas, et `gofmt` pour garder un formatage uniforme partout. Une bonne partie des besoins courants est déjà couverte par la bibliothèque standard (`net/http`, `html/template`, `testing`), ce qui évite d'empiler des dizaines de dépendances.

### Python / Django
Django suit une approche "batteries included" : on arrive avec presque tout prêt dès l'installation (authentification, sessions, migrations, formulaires `ModelForm`, et surtout l'interface `/admin/` générée à partir des modèles). Par rapport à Rails, son architecture MVT (Model-View-Template) reste un peu plus explicite et facile à tracer. La sécurité de base est aussi activée par défaut (protection CSRF, échappement XSS dans les templates, requêtes SQL préparées).

C'est un gros gain de temps sur des applications métier classiques. En face, le typage dynamique de Python oblige à garder de bons tests automatisés pour éviter les mauvaises surprises en production, et les performances brutes restent en dessous de langages compilés comme Go.

## 3. Comparaison sur quelques points clés

### Accès aux données et ORM
On retrouve globalement trois façons de gérer la base de données parmi ces cinq stacks :
- **Les ORM tout intégrés (Ruby on Rails et Python / Django) :** Dans les deux cas, les modèles Python ou Ruby représentent directement les tables de la base, ce qui rend le CRUD très rapide à écrire. Le piège classique reste le problème des requêtes N+1 dès qu'on parcourt des relations sans les précharger (`includes` sur Rails, `select_related` / `prefetch_related` sur Django). Django reste un peu plus explicite sur le schéma puisque chaque champ et contrainte est écrit dans le modèle avant de générer les migrations (`makemigrations` / `migrate`), alors que Rails a davantage tendance à accumuler trop de logique dans les modèles ("fat models").
- **Les approches découplées (NestJS et Elixir / Phoenix) :** NestJS passe en général par TypeORM ou Prisma, qui séparent les entités de l'accès aux données. Prisma génère un client fortement typé très agréable à utiliser, au prix de conversions régulières entre les DTOs de l'API et les objets de la base. Sur Elixir / Phoenix, Ecto pousse cette séparation encore plus loin : `Schema` décrit la donnée, `Changeset` gère les validations sans effet de bord, et `Repo` exécute explicitement les requêtes SQL.
- **Le contrôle direct (Go / Gin) :** Rien n'est imposé. On peut écrire du SQL paramétré directement (`database/sql`), générer du code Go typé depuis des requêtes SQL (`sqlc`), ou ajouter GORM pour aller plus vite sur des opérations simples. Qui est moins confortable au début qu'un gros ORM, mais on sait exactement ce qui part vers la base.

### Concurrence et gestion des ressources
La montée en charge varie fortement selon le runtime :
- **Ruby on Rails et Python / Django** partagent une limite similaire : Ruby et Python ont tous les deux un verrou global qui empêche plusieurs threads de calculer en parallèle dans un même processus. Pour encaisser plus de trafic, on multiplie les workers (Puma côté Rails, Gunicorn côté Django), ce qui fait vite monter la RAM utilisée (facilement 150 à 300 Mo par worker sur Rails). Django peut passer sur un serveur ASGI pour les vues asynchrones, mais dans les deux écosystèmes les tâches longues en arrière-plan demandent un outil en plus.
- **NestJS (Node.js)** repose sur une event loop mono-thread non-bloquante. Tant que le serveur attend des réponses réseau ou base de données, il tient très bien la charge. Par contre, un traitement CPU lourd bloque toute l'instance et oblige à déporter le calcul sur des workers séparés.
- **Go / Gin et Elixir / Phoenix** sont les deux plus à l'aise sur la forte concurrence. Go compile en code natif et répartit des milliers de goroutines très légères (~2 Ko au démarrage) sur tous les cœurs CPU, avec peu de mémoire consommée et des latences très basses. Sur Elixir / Phoenix, la VM BEAM planifie aussi des processus minuscules (~2 Ko) sur tous les cœurs en partageant le temps CPU pour qu'une tâche longue ne bloque pas les autres, avec en bonus du PubSub intégré pour synchroniser plusieurs nœuds sans forcément installer Redis.

### Docker et mise en production
Les stacks compilées donnent les images Docker les plus simples. Un build multi-stage en **Go / Gin** sort un seul binaire statique qui tourne dans une image `alpine` ou `scratch` de quelques dizaines de Mo et démarre presque instantanément. **Elixir / Phoenix** s'en rapproche avec `mix release`, qui génère un bundle autonome avec un runtime BEAM minimal, sans embarquer le code source ni tout Elixir.

Pour les trois autres, l'image embarque le runtime et ses dépendances. En **NestJS**, on passe par un build multi-stage classique : compilation TypeScript vers `dist/`, puis copie dans l'image finale sans les dépendances de dev. En **Python / Django**, une image Python `slim` suffit souvent, suivie des étapes habituelles au déploiement. **Ruby on Rails** est parfois un peu plus lourd à empaqueter quand il faut des outils de compilation pour des gems en C ou un outil JS pour les assets.

### Écosystème et marché de l'emploi
Côté recrutement, **NestJS** et **Python / Django** ont une longueur d'avance grâce à la taille de leurs communautés respectives. Avec NestJS, une équipe peut partager TypeScript entre le front-end et le back-end, ce qui simplifie beaucoup l'organisation. Pour Django, l'atout majeur est de rester dans l'écosystème Python, très répandu en formation, en entreprise et incontournable dès qu'un projet touche à la data ou à l'IA.

**Go / Gin** est aussi très recherché, surtout sur les backends haute performance, les microservices et tout l'environnement cloud/DevOps (Docker, Kubernetes, Prometheus). À côté, **Ruby on Rails** reste solide et mature mais attire moins de projets neufs qu'avant (les postes concernent souvent la maintenance d'applications existantes). Enfin, **Elixir / Phoenix** reste un marché de niche, avec peu de postes juniors mais une communauté fidèle sur les systèmes à forte disponibilité.

## 4. Matrice de décision

| Contexte projet | Option recommandée | Raison principale |
| :--- | :--- | :--- |
| **MVP rapide / Petite équipe full-stack** | **Ruby on Rails** ou **Python / Django** | Scaffolding et conventions rapides sur Rails ; auth, formulaires et `/admin/` prêts d'office sur Django. |
| **Application métier avec back-office et sécurité de base intégrée** | **Python / Django** | Interface `/admin/` générée automatiquement, protections CSRF/XSS actives par défaut, ORM et migrations intégrés. |
| **Projet web lié à la Data Science ou à l'IA** | **Python / Django** | Intégration directe avec les librairies Python (pandas, scikit-learn, PyTorch) sans couche d'interfaçage. |
| **API structurée pour équipe moyenne ou grande** | **NestJS** | TypeScript partagé avec le front-end, architecture modulaire qui impose un cadre commun. |
| **Microservices / Architecture cloud** | **NestJS** ou **Go / Gin** | NestJS pour aller vite dans une équipe JS/TS ; Go / Gin pour la légèreté, la rapidité et la culture cloud-native. |
| **API haute performance / Calculs CPU et latences critiques** | **Go / Gin** | Binaire natif compilé, goroutines multi-cœurs, faible consommation mémoire et contrôle direct du SQL. |
| **Code explicite sans "magie" de framework** | **Go / Gin** | Langage simple, gestion explicite des erreurs par valeur, architecture libre et outils standardisés (`gofmt`). |
| **Application temps réel (chat, collaboratif, suivi live)** | **Elixir / Phoenix** | Processus légers et PubSub natifs capables de tenir des milliers de connexions sans broker externe. |
| **Interface interactive sans framework JS lourd** | **Elixir / Phoenix** (LiveView) ou **Ruby on Rails** (Hotwire) | L'état reste géré côté serveur ; LiveView est particulièrement fluide sur les flux continus. |
| **Budget serveur serré / Maîtrise des ressources** | **Go / Gin** ou **Elixir / Phoenix** | Très faible empreinte mémoire et binaire léger en Go ; exploitation native du multi-cœur et de la concurrence en Elixir. |

## 5. Impact de l'IA générative : pérennité, utilisation et maintenance
- **L'effet du volume de données :** plus un langage et un framework sont répandus sur les dépôts publics, mieux les modèles les connaissent. Cela renforce les écosystèmes déjà dominants et pénalise les technologies plus confidentielles.
- **La baisse du coût de lacement :** l'IA génère en quelques secondes des fichiers répétitifs (DTOs, contrôleurs, schémas, tests), ce qui réduit l'avantage historique des frameworks pensés uniquement pour "écrire moins de code au démarrage".
- **Le besoin de garde-fous pour la maintenance :** comme on produit du code plus vite avec l'IA, le typage statique, un compilateur strict et une architecture explicite deviennent des atouts majeurs pour repérer immédiatement les erreurs ou hallucinations générées.

| Framework | Pérennité avec l'IA | Simplicité d'utilisation (avec IA) | Simplicité de maintenance (avec IA) |
| :--- | :--- | :--- | :--- |
| **Ruby on Rails** | **En recul progressif** (ne disparaîtra pas vite, mais perd son principal avantage) | **Bonne** sur le CRUD classique, mais risques de réponses datées | **Moyenne à délicate** (typage dynamique + magie implicite) |
| **NestJS** | **Très forte** (écosystème TS/Node massivement présent dans les LLM) | **Très bonne** (l'IA gomme la lourdeur du boilerplate initial) | **Très bonne** (architecture imposée + typage TypeScript strict) |
| **Elixir / Phoenix** | **Fragilisée sur les nouveaux projets** (reste solide sur sa niche temps réel) | **Moyenne** (corpus plus petit, plus d'hallucinations et confusions de versions) | **Moyenne** (code propre par nature, mais relecture humaine experte indispensable) |
| **Go / Gin** | **Très forte** (langage simple, stable et pilier du cloud) | **Très bonne** (syntaxe sobre, peu d'ambiguïtés, code prévisible) | **Très bonne** (compilateur strict, code explicite ; juste cadrer l'architecture) |
| **Python / Django** | **Très forte** (langage natif de l'IA et corpus immense) | **Très bonne** (très bien maîtrisé par les LLM, prototypage immédiat) | **Bonne** si encadrée (structure explicite, mais typage dynamique à sécuriser par tests/types) |

### Analyse par framework

- **NestJS (gagnant net avec l'IA) :** NestJS profite directement de l'IA générative. Son principal défaut de devoir créer beaucoup de fichiers pour une fonctionnalité simple disparaît presque entièrement quand une IA génère le module, le contrôleur, le service et les DTOs en une fois. En maintenance, c'est l'un des cadres les plus sûrs pour collaborer avec une IA, l'architecture est rigide et TypeScript bloque à la compilation une grande partie des erreurs générées. Le framework a donc toutes les chances de continuer à croître.
- **Python / Django (pérennité assurée, vigilance en maintenance) :** Python étant le langage central de l'écosystème IA et l'un des plus représentés dans les données d'entraînement, Django reste très simple à utiliser avec une IA. La structure MVT explicite aide l'IA à naviguer dans le projet sans se perdre. En revanche, pour la maintenance sur le long terme, le typage dynamique de Python laisse passer plus facilement des bugs subtils introduits par l'IA, il faut compenser avec des annotations de types (`mypy` / `pyright`) et une bonne suite de tests. Django ne risque pas de mourir, porté par la place centrale de Python.
- **Go / Gin (très adapté à l'IA sur la durée) :** Go a été conçu pour être simple, stable et explicite, ce qui en fait un excellent langage pour la génération de code. Il y a peu de façons différentes d'écrire la même chose, donc les IA produisent un code fiable, lisible et rarement obsolète. En maintenance, le compilateur strict et le retour explicite des erreurs attrapent vite les oublis de l'IA. Le seul point d'attention avec Gin est l'absence d'architecture imposée : sans consignes claires, l'IA peut disperser la logique métier. Avec des conventions d'équipe documentées, le duo Go / Gin est l'un des plus durables et faciles à maintenir.
- **Ruby on Rails (survie par l'existant, mais avantage érodé) :** Rails ne va pas mourir brutalement vu le nombre d'applications déjà en production, mais l'IA générative affaiblit son argument principal. Là où Rails gagnait grâce à sa vitesse de prototypage, un développeur assisté par IA démarre désormais presque aussi vite en TypeScript ou en Go. Côté utilisation, les IA connaissent bien Rails mais mélangent parfois d'anciennes pratiques avec les versions récentes (Hotwire/Turbo). En maintenance, le typage dynamique combiné à la "magie" implicite (callbacks Active Record, métaprogrammation) complique le travail de l'IA, qui peut introduire des effets de bord difficiles à voir sans tests solides.
- **Elixir / Phoenix (niche technique qui résiste, mais peu aidée par l'IA) :** C'est le framework le plus exposé à l'effet "biais de popularité" des IA. Comme le volume de code Elixir public est bien plus faible que celui de Python ou TypeScript, les IA hallucinent davantage, confondent des versions de LiveView ou proposent des patterns peu idiomatiques. L'IA aide tout de même à comprendre les bases fonctionnelles au début, mais elle ne remplace pas un développeur expérimenté pour maintenir le projet (notamment autour d'OTP et de la concurrence). Phoenix ne devrait pas disparaître grâce à ses qualités techniques uniques en temps réel, mais l'IA risque d'accentuer son statut de technologie de niche.

## 6. Conclusion

Il n'y a pas une technologie à mettre systématiquement devant les autres. Chacune a ses points forts et ses compromis, que ce soit sur la vitesse de développement, l'encadrement du code, la montée en charge, le temps réel ou la facilité de travail avec l'IA générative. Le choix se fait donc au cas par cas selon le contexte du projet, les contraintes techniques et ce que l'équipe maîtrise déjà, comme résumé dans la matrice de décision ci-dessus.
