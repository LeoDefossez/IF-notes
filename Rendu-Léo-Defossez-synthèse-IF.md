## 1. Technologie abordée : RoR

## Notes - Présentation : langage proche du langage naturel, réalisé pour simplifier le travail

Trois principes Ruby :
- Developer happiness (conçu pour le plaisir du développeur)
- Principe de moindre surprise (noms de méthodes explicites)
- Convention over configuration (utilise des conventions pour écrire moins de code)
  Ils expliquent : pourquoi une ligne ruby se lit souvent comme une phrase

En ruby, tout est objet (nil, true et false, et même les entiers le sont aussi)

Explication technique des points basiques du langage parcourus

Écosystème de Ruby :
on utilise la bibliothèque “gem” pour ajouter des fonctionnalités

Exemple en live de la syntaxe en écrivant un code de base

Kahoot un peu trop technique, et manque d’explication après les réponses

Explication précise de “convention over configuration”, en expliquant ce que le framework Rails réalise en traduction code et technique (exemple class User -> table users, et autres)

Explication du framework et des exemples du routeur, contrôleur, modèle à la vue en elle-même, avec des responsabilités et façons de coder différentes

Analyse développée des limites et de la sécurité qu’offre Ruby et Rails


## Notes - TP : ajout de la fonctionnalité de dépenses sur leur application Splitly

Organisation du TP sous forme de petites missions progressives guidées par des tests

Mise en pratique directe de l'architecture MVC vue pendant la présentation :
- La donnée avec le modèle et la base
- Le contrôleur et les routes pour faire le lien
- Les vues pour rendre le tout visible et utilisable

Démonstration concrète de la "magie" des conventions Rails :
- Très peu de lignes de code suffisent pour générer des tables et des formulaires complets
- Rails fait le lien tout seul entre les noms au pluriel et au singulier

Bonne sensibilisation à la sécurité dans le code :
- Ils insistent sur le fait de ne jamais faire confiance aux formulaires et de valider les droits côté serveur

Découverte de la console interactive pour tester son code en direct sans recharger l'application

Approche par les tests (TDD) : agréable de voir le test rouge passer au vert quand le code est bon

Sensibilisation à la performance :
- Comparaison entre laisser Ruby tout calculer en mémoire et laisser la base de données faire le calcul directement

Livret de TP bien structuré :
- Des questions d'observation pour faire réfléchir plutôt que juste copier du code
- Présence d'indices et des solutions en fin de document pour éviter que certains restent bloqués

Le groupe passe dans les rangs pour aider et expliquer quand des personnes sont bloquées



## Notes avantages et faiblesses de Ruby / RoR

Points forts (Forces) :
- Vitesse de développement et Time to Market : idéal pour sortir un MVP rapidement grâce aux conventions qui évitent le code répétitif
- Syntaxe lisible et expressive, proche du langage naturel (Developer Happiness, Principe de moindre surprise)
- Modèle "tout objet" (même les entiers, nil, true et false sont des objets)
- Framework "tout-en-un" : ORM (ActiveRecord), base de données, migrations, sécurité et tests intégrés dès l'installation
- Sécurité native robuste : CSRF, injections SQL (requêtes préparées), Strong Parameters et scanner statique intégré (Brakeman)
- Écosystème mature (+25 ans) et riche (+180 000 gems via Bundler)
- Console interactive (rails console) très pratique pour tester et débugger en direct

Points faibles (Limites) :
- Performances d'exécution et mémoire inférieures à des technos compilées (Go, Rust, Java) ou Node.js sur du calcul intensif
- Moins adapté aux calculs lourds (CPU) ou au traitement massif en temps réel
- Piège de performance classique de l'ORM : le problème N+1 sur les requêtes (oblige à utiliser `includes` et à penser SQL dès que le volume grandit)
- Monolithe par défaut : rapide à lancer, mais coûteux et complexe à faire évoluer vers une architecture microservices
- Effet "boîte noire" : beaucoup de magie et de conventions implicites, parfois déroutant pour débugger au début
- Typage dynamique : les erreurs n'apparaissent qu'au runtime, exigeant une couverture de tests très stricte
- Communauté et marché plus restreints aujourd'hui face à l'essor de TypeScript/Node et Python






## 2. Technologie abordée : nestJs

## Notes - Présentation : framework backend structuré et modulaire pour Node.js

Objectif principal de NestJS :
Apporter une structure stricte, robuste et standardisée au monde Node.js (souvent trop libre avec Express brut) en s'inspirant de l'architecture d'Angular.

Trois piliers fondamentaux de NestJS :
- TypeScript natif : typage fort pour sécuriser le code et éviter les bugs bêtes à l'exécution
- Architecture modulaire : découpage clair de l'application en blocs indépendants et réutilisables
- Injection de dépendances : le framework assemble les composants entre eux automatiquement sans qu'on ait à les créer à la main

Clarification des 3 briques clés d'une fonctionnalité :
- Module (@Module) : la "boîte" qui regroupe et organise tout ce qui touche à une même fonctionnalité
- Contrôleur (@Controller) : la "porte d'entrée" qui reçoit les requêtes (URL / routes HTTP) et renvoie la réponse
- Service (@Injectable) : le "cerveau" qui contient la logique métier et fait les vrais calculs

Utilisation des décorateurs (avec le @) pour définir le rôle de chaque composant de manière lisible et sans code répétitif

Écosystème et fonctionnement :
- S'exécute sur Node.js en utilisant Express sous le capot pour le moteur web
- Fournit tout le nécessaire d'office : sécurité, validation des formulaires et documentation automatique (Swagger)

Exemple en live montrant la création d'une route simple de bout en bout

Kahoot pour tester la compréhension

Analyse des forces (standard en entreprise, scalabilité pour gros projets) et des limites (courbe d'apprentissage, un peu verbeux pour un simple MVP)



## Notes - TP : ajout de la fonctionnalité de dépenses

Organisation du TP sous forme d'étapes progressives guidées par des tests

Mise en place rapide et efficace :
- Pas de base de données lourde à configurer (utilisation d'une fausse base en mémoire pour éviter les blocages d'installation)

Mise en pratique directe de l'architecture NestJS :
- Découpage net entre Modules, Contrôleurs (gestion des requêtes) et Services (logique métier)
- Utilisation de l'injection de dépendances pour relier les composants sans instanciation manuelle

Sécurisation et validation des données :
- Utilisation de DTO pour valider automatiquement les données reçues avant d'exécuter le code
- Utilisation de Guards pour restreindre l'accès ou la suppression aux seuls utilisateurs autorisés

Documentation interactive (Swagger) :
- Visualisation directe des routes de l'API et de leur contrat dans le navigateur

Approche par les tests (TDD) :
- Agréable et motivant de voir les tests passer du rouge au vert à chaque étape

Support pédagogique bien pensé :
- Fiches claires avec indices pour avancer en autonomie
- Système de script de rattrapage pour éviter que quiconque reste bloqué
- Le groupe passe régulièrement dans les rangs pour aider



## Notes avantages et faiblesses de NestJS

## Notes avantages et faiblesses de NestJS

Points forts :
- Architecture claire et standardisée : structure stricte et éprouvée (Modules, Contrôleurs, Services) qui évite le désordre habituel d'un projet Node.js et facilite le travail en équipe
- TypeScript natif : typage statique fort apportant une grande robustesse, l'autocomplétion dans l'IDE et la détection des erreurs avant l'exécution
- Injection de dépendances : composants découplés qui rendent l'application très modulaire et simplifient grandement l'écriture des tests unitaires
- Enterprise-ready et scalabilité : conçu dès le départ pour supporter de gros projets, des monolithes modulaires ou des microservices (gRPC, RabbitMQ, WebSockets)
- Écosystème riche et complet : intégration native et rapide d'outils modernes (ORM Prisma/TypeORM, validation par DTO, sécurité avec Guards, documentation Swagger automatique)
- Performances en I/O : modèle asynchrone non-bloquant de Node.js très efficace pour les APIs et possibilité de basculer d'Express à Fastify pour de très hauts débits
- Cohérence Fullstack TypeScript : permet d'utiliser le même langage et de partager des modèles ou DTOs entre le frontend (React, Angular, Vue) et le backend

Points faibles / limites :
- Courbe d'apprentissage élevée : bien plus exigeant à prendre en main qu'Express ou Flask, nécessitant de comprendre TypeScript, la POO, les décorateurs et l'injection de dépendances
- Verbosité et surcharge initiale (Boilerplate) : demande d'écrire beaucoup de fichiers et de classes même pour un simple CRUD (peut être "overkill" pour un petit projet ou un MVP rapide)
- Moins adapté aux calculs lourds (CPU) : contrainte inhérente à l'Event Loop mono-thread de Node.js sur les traitements mathématiques ou les calculs intensifs
- Forte dépendance aux décorateurs et métadonnées : syntaxe très spécifique liée à `reflect-metadata` qui peut parfois compliquer le débogage ou les montées de versions de TypeScript
- Effet "boîte noire" de l'injection : les erreurs d'injection de dépendances au démarrage (provider ou module oublié) peuvent être cryptiques pour un débutant
- Temps de démarrage et compilation : nécessite une étape de build TypeScript et consomme plus de mémoire au lancement qu'un framework minimaliste
- Approche très orientée objet : sa ressemblance avec le monde Java (Spring) ou C# (.NET) peut déplaire aux développeurs habitués à la programmation fonctionnelle plus légère de JavaScript