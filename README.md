<div align="center">

![Handy Christ TSOKA PEME : Data, Machine Learning, IA et développement full stack](https://raw.githubusercontent.com/MonsterH-H/MonsterH-H/main/assets/hero-banner.svg)

### Des données brutes à l'application que l'on utilise

Élève ingénieur en 5ᵉ année, Sciences des Données · Casablanca, Maroc<br/>
**Ouvert à un stage de fin d'études, une alternance ou des missions freelance**

[Portfolio](https://handytsoka.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) · [E-mail](mailto:handytsoka89@gmail.com) · [GitHub](https://github.com/MonsterH-H?tab=repositories)

</div>

---

## À propos

Je pars d'un besoin concret : fiabiliser un traitement, rendre des données compréhensibles, simplifier une opération quotidienne. Puis je construis la chaîne complète, de la préparation des données au modèle, de l'API jusqu'à l'interface.

**Ce que je peux apporter à une équipe :**

- **Data et décisionnel.** Construire des pipelines, des modèles en étoile et des indicateurs que l'on peut retracer jusqu'à leur source.
- **Machine learning.** Entraîner, évaluer, expliquer et mettre en service des modèles, en disant clairement ce que les scores prouvent et ne prouvent pas.
- **IA générative.** Intégrer des LLM dont les réponses s'appuient sur des documents ou des calculs vérifiables.
- **Développement produit.** Livrer des applications web et mobiles avec authentification, gestion des rôles, tests et déploiement.

**Explorer :** [Projets phares](#projets-phares) · [Data et machine learning](#data-et-machine-learning) · [Produits et applications](#produits-et-applications) · [Backend et systèmes](#backend-et-systèmes) · [Compétences](#boîte-à-outils)

---

## Projets phares

### HESYD-ONE

**Retrouver le bon document, et pouvoir prouver qu'il a été archivé.**

Les documents arrivent par plusieurs canaux, se dispersent, et il devient difficile de les retrouver ou de vérifier qu'ils n'ont pas été altérés. HESYD-ONE les reçoit depuis WhatsApp, le web ou Drive, les classe et ne les déclare archivés qu'après vérification de leur empreinte. Un agent répond ensuite aux questions en citant les pièces utilisées, et peut produire un livrable à partir de leur contenu.

**Résultats :** 63 routes API, 14 outils accessibles à l'agent et une isolation entre organisations vérifiée par un test.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `pgvector` `Google Document AI` `n8n` `Docker`

[Voir le code et la documentation →](https://github.com/MonsterH-H/HESYD-ONE)

### EDIA

**Des données commerciales à la décision, avec des chiffres explicables.**

Une réponse d'IA sans calcul traçable ne permet pas de justifier une décision. EDIA calcule d'abord les indicateurs avec des règles déterministes, puis applique des modèles de prévision, de détection d'anomalies et de segmentation, et propose des scénarios. L'assistant n'intervient qu'ensuite, pour expliquer ces résultats.

**Résultats :** plus de 1,6 million de lignes dans deux jeux de données réels, 7 modèles réutilisables, 72 opérations d'API documentées et 196 tests réussis.

`Python` `FastAPI` `pandas` `scikit-learn` `Pytest` `GitHub Actions`

*Code privé, démonstration sur demande.*

### AIDIP

**Interroger Microsoft Fabric en langage courant, sans écrire de DAX.**

Les équipes métier ont des questions, mais pas toujours les compétences pour écrire les requêtes. AIDIP traduit la question en DAX, exécute la requête sur le modèle sémantique, puis confronte l'interprétation aux résultats obtenus. Les droits d'accès aux données sont appliqués par RLS.

**Résultats :** une version publique (v3) avec un pipeline de génération DAX en sept étapes, 23 pages et 14 entités protégées. La version privée (v4) ajoute l'authentification Microsoft Entra ID, un espace d'administration et des exports PDF, PowerPoint et CSV.

`React` `Microsoft Fabric` `DAX` `Azure OpenAI` `Entra ID`

[Voir la version publique →](https://github.com/MonsterH-H/aidip-generator)

### OmniAd AI

**D'un brief à une campagne, en français, en anglais et en arabe.**

Une petite équipe produit souvent ses textes, visuels, vidéos et voix off séparément, puis les adapte langue par langue. OmniAd AI réunit ces quatre formats dans un même produit, avec une interface qui gère l'écriture de droite à gauche. Si une génération échoue, les crédits sont restitués.

**Résultats :** quatre studios de création et cinq modèles NVIDIA NIM intégrés, avec une parité des traductions vérifiée.

`Next.js` `React` `PostgreSQL` `Prisma` `NVIDIA NIM` `ffmpeg` `Redis`

*Code privé, démonstration sur demande.*

### Valify

**Réduire le risque de rendez-vous non honorés.**

Un agenda classique enregistre un créneau, sans engagement du client. Valify propose une réservation publique sans création de compte, avec acompte ou empreinte bancaire, conditions d'annulation affichées et suivi des remboursements et des litiges.

**Résultats :** neuf parcours critiques testés de bout en bout et une contrainte en base contre les doubles réservations. Le lancement avec de vrais paiements reste à valider.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Polar` `Playwright`

*Code privé, démonstration sur demande.*

---

## Data et machine learning

### Smart Startup AquaTech

Un projet académique autour d'AquaSentinel, une startup fictive, qui traite trois problèmes d'aquaculture, de l'audit des données jusqu'à l'inférence par API.

- **Qualité de l'eau :** un Random Forest classe les relevés à partir de 14 mesures. Sur 4 300 observations synthétiques, il atteint 98,72 % d'accuracy et 98,73 % de F1 macro.
- **Prix du poisson :** une régression linéaire, évaluée sur un jeu de 2 281 observations, obtient une MAE de 42,12 TL et un R² de 70,07 %.
- **Profils de bassins :** un K-Means à trois groupes, nombre imposé par l'exercice, obtient un score de silhouette de 0,404.

Les données de qualité de l'eau étant générées à partir de règles, ces scores ne prouvent pas une performance sur le terrain.

`Python` `scikit-learn` `FastAPI`

[Code](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH) · [Rapport final](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH/blob/main/rapport_final/rapport_final_aquatech.pdf)

### Petola · Prévision de production d'un puits

Une estimation seule ne suffit pas à un opérateur : il doit savoir ce qui l'influence. Petola prédit la production journalière à partir de sept paramètres, explique le résultat avec SHAP et compare trois scénarios. Le jeu compte 15 641 observations.

`Python` `Random Forest` `SHAP` `Streamlit` `Plotly`

[Code](https://github.com/MonsterH-H/Petola) · [Démonstration (connexion requise)](https://petoladata.streamlit.app)

### OncoAI PRO · Classification du risque

Comment présenter une estimation de risque sans la réduire à une valeur opaque ? L'application classe 23 variables en trois niveaux de risque, affiche les facteurs analysés et conserve l'historique des prédictions. Les classes du jeu public étant très séparables, ses scores parfaits ne constituent pas une validation clinique : c'est un prototype, pas un outil de diagnostic.

`Python` `scikit-learn` `ONNX` `Streamlit` `SQLAlchemy`

[Code](https://github.com/MonsterH-H/Cancerdetesction) · [Démonstration (connexion requise)](https://cancerdetesction.streamlit.app)

### Business Intelligence · Ventes et achats

Sans définitions communes, chacun calcule ses indicateurs à sa façon. Ce projet consolide les sources dans un modèle en étoile et fixe les règles de calcul une fois pour toutes : 29 mesures DAX, quatre pages de rapport, 2 540 ventes et 2 507 achats.

`Power BI` `DAX` `Power Query` `Excel`

[Code](https://github.com/MonsterH-H/Business-Inteligence)

### MVTec · Détection d'anomalies industrielles

Les défauts sont rares, les pièces normales abondantes. Cette étude reproduit PatchCore sur des images de transistors : le modèle apprend à partir d'exemples normaux, puis localise les écarts sur des cartes de chaleur. Il s'agit d'un prototype de recherche.

`TensorFlow` `EfficientNet-B0` `OpenCV` `scikit-learn`

[Code](https://github.com/MonsterH-H/mvtec-transistor)

### Prompt Engineering Lab

Une consigne plus précise améliore-t-elle la réponse, ou coûte-t-elle seulement plus cher ? Ce laboratoire compare côte à côte une demande simple et six techniques de prompt, avec le comptage des tokens en temps réel. La qualité reste jugée par l'utilisateur.

`React 19` `Vite` `API Claude`

[Code](https://github.com/MonsterH-H/prompt-engineering-lab)

---

## Produits et applications

### Postula · Carrière et prospection *(en développement)*

Candidatures et prospection commerciale se suivent mal dans un même fil. Postula les sépare en deux espaces, l'un pour les CV, les offres et les candidatures, l'autre pour les prospects et les campagnes. Les suggestions de l'IA restent vérifiables et les envois demandent les consentements requis. La CI indique 1 825 tests réussis.

`Next.js 16` `TypeScript` `PostgreSQL` `Prisma` `Auth.js` `n8n` · *Code privé*

### BuildingSense · Suivi de chantier

Budgets, équipes, matériel et documents sont souvent éparpillés. BuildingSense les réunit dans une application en ligne, avec des droits selon trois rôles et des rapports exportables en PDF.

`React` `Vite` `Supabase` `Recharts` `jsPDF` · *Code privé*

[Voir l'application →](https://buildingsense.vercel.app/)

### Pharma Manager · Stocks et ventes

Pour anticiper les ruptures, l'application centralise le catalogue, les mouvements de stock et les ventes, et signale les stocks bas. Elle est déployée, avec une API documentée.

`Django REST` `React 19` `PostgreSQL` `Docker` `Nginx`

[Code](https://github.com/MonsterH-H/pharma-manager) · [Application (connexion requise)](https://pharma-manager-sigma.vercel.app/)

### Pharmaflow · Ordonnances du patient à la pharmacie

Le patient photographie son ordonnance, choisit une pharmacie et suit le traitement de sa demande. L'application mobile compte 22 écrans, avec inscription par OTP, recherche géolocalisée et notifications.

`Spring Boot` `Flutter` `React` `PostgreSQL` `Twilio` `Firebase`

[Code de l'application mobile](https://github.com/MonsterH-H/pharmaflow_mobile) · *Backend et web privés*

### Académie AMDRH · Formation au handball

Une plateforme pour suivre les cours, les évaluations et les compétences validées, avec messagerie, forum et certificats vérifiables par QR code. Elle comprend cinq rôles, plus de 40 permissions et 72 routes API.

`Next.js` `PostgreSQL` `Prisma` `NextAuth` `Socket.IO`

[Code](https://github.com/MonsterH-H/amdrh-academy) · [Application](https://amdrhacademy.vercel.app/)

### SchoolGest · Portail scolaire

Inscriptions, emplois du temps, présences et évaluations réunis, avec un espace pour l'administration, les enseignants et les élèves. L'interface est disponible en arabe et en anglais, et l'API expose 117 points d'accès.

`Spring Boot` `Angular 19` `PostgreSQL` `JWT` `Docker`

[Backend](https://github.com/MonsterH-H/SchoolGest-backend) · [Frontend](https://github.com/MonsterH-H/SchoolGest-frontend)

---

## Backend et systèmes

### AlphaEngine · Terminal de trading

Ne jamais confondre un ordre de démonstration avec un ordre réel. AlphaEngine sépare les environnements Binance et Alpaca, et contrôle le risque avant chaque envoi. Il compte 73 routes API et 214 tests unitaires. Aucun rendement financier n'est revendiqué.

`Next.js 16` `TypeScript` `Prisma` `Docker` `GitHub Actions` · *Code privé*

### FleetOpti AI · Gestion de flotte

Un modèle resté dans un notebook n'aide personne. Ici, les modèles de maintenance et d'émissions sont exportés en ONNX et exécutés directement par le backend Java, à côté du suivi des positions et des événements.

`Spring Boot` `ONNX Runtime` `PostGIS` `Kafka` `WebSocket` `Drools`

[Partie machine learning](https://github.com/MonsterH-H/fleetopti_ml) · *Backend privé*

### E-Vignette Maroc · Stage chez BITS, Casablanca

Gestion des demandes de vignette avec trois espaces (citoyen, agent, administrateur), calcul du tarif, document à QR code et journal d'audit. Le paiement est simulé.

`Spring Boot` `Spring Security` `Angular` `PostgreSQL` · *Code privé*

### ServiceDiscovery · Architecture microservices

Une démonstration pédagogique pour ne plus écrire les adresses des services en dur : registre Eureka, API Gateway et appels OpenFeign, répartis en quatre modules.

`Spring Boot` `Spring Cloud` `Eureka` `OpenFeign`

[Code](https://github.com/MonsterH-H/ServiceDiscovery)

---

## Boîte à outils

**Data et BI :** Python, pandas, Power BI, DAX, Power Query

**Machine learning :** scikit-learn, TensorFlow, SHAP, ONNX, OpenCV

**IA générative :** Azure OpenAI, API Claude, NVIDIA NIM, pgvector, n8n

**Backend :** FastAPI, Django, Spring Boot, Kafka, PostgreSQL

**Web et mobile :** TypeScript, Next.js, React, Angular, Flutter

**Qualité, sécurité et déploiement :** Pytest, Playwright, GitHub Actions, Docker, JWT, OAuth, RLS

---

<div align="center">

## Travaillons ensemble

Vous avez un besoin autour de la data, de l'IA ou d'un produit web ?<br/>
Je serais ravi d'en discuter.

**[handytsoka89@gmail.com](mailto:handytsoka89@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) · [Portfolio](https://handytsoka.vercel.app/)

<sub>Les projets privés peuvent faire l'objet d'une démonstration sur demande.</sub>

</div>
