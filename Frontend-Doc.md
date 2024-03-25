## À Propos

Ce projet représente une interface utilisateur React pour notre application.

## Docker

Actuellement, aucun conteneur Docker n'est disponible.

## GIFT text format render (source code)

The original code has been developed to create a VS extension to support GIFT text format.

The code can be found here: [https://codesandbox.io/s/gift-templates-iny09](https://codesandbox.io/s/gift-templates-iny09)

We decided to reuse this code because it provides a preview close to how looks like quizzes in Moodle. Which is a well-known platform at École de technologie supérieure (ÉTS).

In order to reuse the code, we had to install the following NPM packages:

-   [katex](https://www.npmjs.com/package/katex) : A fast, easy-to-use JavaScript library for TeX math rendering on the web.
-   [marked](https://www.npmjs.com/package/marked) : A markdown parser and compiler. Built for speed.
-   [nanoid](https://www.npmjs.com/package/nanoid) : A tiny (108 bytes), secure, URL-friendly, unique string ID generator for JavaScript.
-   [gift-pegjs](https://www.npmjs.com/package/gift-pegjs) : A GIFT parser for JavaScript using PEG.js.
-   [@types/katex](https://www.npmjs.com/package/@types/katex) : TypeScript definitions for katex.
-   [@types/marked](https://www.npmjs.com/package/@types/marked) : TypeScript definitions for marked.
-   [@types/nanoid](https://www.npmjs.com/package/@types/nanoid) : TypeScript definitions for nanoid.

## Dossiers

* `public` : Contient les ressources et images pour le projet.
* `rapport` : Contient la documentation complète du projet ainsi que des documents pour les PFE.
* `src`
* `src\components` : Comprend des composants réutilisables sur les pages.
* `src\pages` : Contient les pages principales du projet.
* `src\services` : Inclut des utilitaires pour le projet.
* `src\Types` : Modèles de quiz pour différentes parties du quiz.

## Fonctions Principales

### App.js

Il s'agit de la page principale de l'application, servant de commutateur entre les modes enseignant et étudiant.

### \services\WebsocketService.tsx

Ce fichier gère tout le trafic WebSocket.

### \services\ApiService.tsx

Ce fichier gère tout le trafic API entre le frontend et le backend. Il fait aussi la gestion de la session utilisateur en sauvegardant le token JWT et en l'envoyant au besoin avec les appels API.
