<div align="center">

# $\Huge\color{#2F81F7}\textsf{Handy Christ TSOKA PEME}$

### Data, intelligence artificielle et ingénierie logicielle

Je construis des applications de data et d'IA, de la donnée brute au déploiement.

[Portfolio](https://handytsoka.vercel.app/) &nbsp;&nbsp;&nbsp; [LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) &nbsp;&nbsp;&nbsp; [E-mail](mailto:handytsoka89@gmail.com) &nbsp;&nbsp;&nbsp; [GitHub](https://github.com/MonsterH-H?tab=repositories)

Casablanca, Maroc

[Savoir-faire](#savoir-faire) &nbsp;&nbsp;&nbsp; [Études de cas](#etudes) &nbsp;&nbsp;&nbsp; [Data](#data) &nbsp;&nbsp;&nbsp; [Produits](#produits) &nbsp;&nbsp;&nbsp; [Backend](#backend) &nbsp;&nbsp;&nbsp; [Contact](#contact)

</div>

---

Je pars d'un besoin métier et je construis la réponse de bout en bout : préparer les données, entraîner ou intégrer les modèles, exposer une API, concevoir l'interface, tester puis déployer. Quand un impact n'a pas été mesuré, je ne l'annonce pas.

<a id="savoir-faire"></a>

## $\color{#2F81F7}\textsf{Savoir-faire}$

**IA générative et RAG**<br/>
Réponses appuyées sur des documents et citées, agents à outils, modèles de langage ancrés dans les calculs, génération multimodale et prompt engineering.<br/>
`Azure OpenAI` `API Claude` `NVIDIA NIM` `Google Document AI` `pgvector` `n8n`

**Data et machine learning**<br/>
Préparation des données, indicateurs traçables, prévision, classification, détection d'anomalies et explicabilité.<br/>
`Python` `pandas` `scikit-learn` `TensorFlow` `OpenCV` `SHAP` `ONNX` `Power BI` `DAX` `Power Query`

**Développement web, mobile et backend**<br/>
Applications complètes avec gestion des rôles, temps réel, paiements et interfaces multilingues.<br/>
`TypeScript` `Next.js` `React` `Angular` `Flutter` `FastAPI` `Django` `Spring Boot` `Kafka` `PostgreSQL` `Prisma` `Supabase` `Redis`

**DevOps et qualité**<br/>
Intégration continue, conteneurisation, déploiement, contrôles de santé, plan de reprise d'activité et tests jusqu'au parcours complet.<br/>
`GitHub Actions` `Docker` `Docker Compose` `Nginx` `Pytest` `Playwright`

**Sécurité**<br/>
Authentification, contrôle des accès et protection des données, avec prise en compte du RGPD.<br/>
`JWT` `OAuth avec PKCE` `2FA TOTP` `RLS` `HMAC` `AES-256-GCM` `Argon2id`

---

<a id="etudes"></a>

## $\color{#0F9D8A}\textsf{Études de cas}$

<a id="hesyd-one"></a>

### $\color{#0F9D8A}\textsf{HESYD-ONE}$

**Archivage documentaire vérifié et agent qui cite ses sources**

Les documents arrivent par plusieurs canaux. Sans historique ni sources, il est difficile de les retrouver ou de prouver qu'une pièce a été archivée sans altération.

Une plateforme multi-organisations qui reçoit les fichiers par WhatsApp, web et Drive, puis les classe. Un document n'est déclaré archivé qu'après vérification de son empreinte. L'agent répond à partir des fichiers indexés, cite les pièces utilisées et peut produire un livrable.

**Décision clé.** L'archivage est conditionné à la vérification de l'empreinte : recevoir un fichier ne suffit pas à le déclarer archivé. L'isolation entre organisations est couverte par un test.

> **Résultats.** 63 routes API, 14 outils accessibles à l'agent, un test d'isolation entre organisations et des objectifs de reprise après incident (service sous 8 h, perte de données limitée à 24 h).

`Next.js` `React` `PostgreSQL` `Prisma` `pgvector` `Google Document AI` `WhatsApp Cloud API` `n8n` `Docker`

[Voir le code](https://github.com/MonsterH-H/HESYD-ONE)

<br/>

<a id="aidip"></a>

### $\color{#0F9D8A}\textsf{AIDIP}$

**Interroger Microsoft Fabric en langage courant, avec des réponses confrontées aux chiffres**

Les équipes métier veulent des réponses sans écrire de DAX, et une interprétation générée par un LLM ne doit pas dépasser ce que les données permettent d'affirmer.

La question devient une ou plusieurs requêtes DAX, exécutées sur le modèle sémantique. L'interprétation est ensuite confrontée aux résultats obtenus, et les droits d'accès sont appliqués par RLS.

**Décision clé.** Les calculs sont exécutés par le modèle sémantique, pas devinés par le LLM. Son interprétation est ensuite comparée aux résultats.

> **Résultats.** Version publique (v3) : 23 pages, 64 composants, 14 entités protégées et un pipeline DAX en sept étapes. Version privée (v4) : espace d'administration de sept pages et exports PDF, PowerPoint éditable et CSV.

`React` `Microsoft Fabric` `DAX` `Azure OpenAI` `NextAuth` `Microsoft Entra ID` `pdf-lib`

[Voir la version publique](https://github.com/MonsterH-H/aidip-generator)

<br/>

<a id="edia"></a>

### $\color{#2F81F7}\textsf{EDIA}$

**Aide à la décision où chaque chiffre peut être retracé**

Une direction ne peut pas vérifier une décision fondée sur une réponse d'IA sans calcul traçable.

Un backend qui ingère les données, calcule les indicateurs avec des règles déterministes, entraîne des modèles de prévision, d'anomalie et de segmentation, propose des scénarios, puis explique les résultats.

**Décision clé.** Séparer le calcul de l'explication : les indicateurs restent déterministes et une graine fixe permet de reproduire les expériences.

> **Résultats.** Plus de 1,6 million de lignes dans deux jeux réels, 7 modèles réutilisables, 64 chemins et 72 opérations d'API, 196 tests réussis et des expériences reproductibles.

`Python` `FastAPI` `pandas` `scikit-learn` `Pytest` `GitHub Actions` `Resend` `UploadThing`

*Code privé, démonstration sur demande.*

<br/>

<a id="valify"></a>

### $\color{#8B5CF6}\textsf{Valify}$

**Réservation engageante : acompte, conditions acceptées et aucun doublon**

Un créneau non honoré est du temps perdu, et un agenda classique ne recueille ni engagement ni preuve des conditions.

Une réservation sans compte client, avec acompte ou empreinte bancaire, règles d'annulation, remboursements et litiges.

**Décision clé.** Empêcher la double réservation dans la base elle-même, et pas seulement dans l'interface.

> **Résultats.** Neuf parcours critiques testés de bout en bout et contrainte en base contre les doubles réservations. Le lancement avec de vrais paiements reste à valider.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Polar` `Resend` `Playwright`

*Code privé, démonstration sur demande.*

<br/>

<a id="omniad-ai"></a>

### $\color{#0F9D8A}\textsf{OmniAd AI}$

**Publicités en français, anglais et arabe : texte, image, vidéo et voix off**

Une petite équipe produit souvent chaque format séparément puis l'adapte à chaque langue, l'arabe ajoutant l'écriture de droite à gauche.

Quatre studios et un assistant dans un même produit. Les demandes sont modérées, les crédits débités de façon cohérente et restitués si une génération échoue.

**Décision clé.** Traiter l'échec comme un cas normal : le débit des crédits reste cohérent et le remboursement est prévu.

> **Résultats.** Cinq modèles NVIDIA NIM intégrés, interface en trois langues avec parité des traductions vérifiée et suivi de chaque génération jusqu'au résultat.

`Next.js` `React` `PostgreSQL` `Prisma` `NVIDIA NIM` `ffmpeg` `Redis` `UploadThing` `Polar`

*Code privé, démonstration sur demande.*

<br/>

<a id="data"></a>

## $\color{#2F81F7}\textsf{Data, machine learning et LLM}$

<a id="smart-startup-aquatech"></a>

### $\color{#2F81F7}\textsf{Smart Startup AquaTech}$

**Trois modèles pour l'aquaculture : qualité de l'eau, prix du poisson, profils de bassins**

Projet académique autour d'une startup fictive, AquaSentinel, traitant trois questions distinctes.

Audit des données, puis classification par Random Forest, régression linéaire, clustering K-Means et inférence par API.

> Classification : 98,72 % d'accuracy et 98,73 % de F1 macro sur 4 300 observations synthétiques. Prix : MAE de 42,12 TL et R² de 70,07 % sur 2 281 observations. Clustering : silhouette de 0,404 pour les trois groupes imposés. Les données synthétiques ne prouvent pas une performance sur le terrain.

`Python` `scikit-learn` `FastAPI`

[Voir le code](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH) &nbsp;&nbsp;&nbsp; [Lire le rapport](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH/blob/main/rapport_final/rapport_final_aquatech.pdf)

<br/>

<a id="petola"></a>

### $\color{#2F81F7}\textsf{Petola}$

**Prévoir la production d'un puits et montrer ce qui l'influence**

Une estimation seule ne dit pas à l'opérateur quels paramètres pèsent ni ce que donneraient d'autres hypothèses.

Un modèle à sept paramètres expliqué par SHAP, avec trois scénarios (optimiste, nominal, pessimiste) et des vues d'analyse historique.

> Jeu de 15 641 observations et tests pytest. Aucun taux de précision n'est annoncé, faute de validation croisée documentée.

`Python` `Random Forest` `SHAP` `Streamlit` `Plotly`

[Voir le code](https://github.com/MonsterH-H/Petola) &nbsp;&nbsp;&nbsp; [Démonstration, connexion requise](https://petoladata.streamlit.app)

<br/>

<a id="oncoai-pro"></a>

### $\color{#2F81F7}\textsf{OncoAI PRO}$

**Une estimation de risque qui montre ses facteurs**

Une valeur opaque est peu utile pour analyser des paramètres cliniques.

Une application qui classe 23 variables en trois niveaux de risque, affiche les facteurs analysés et journalise les prédictions.

> Application de sept pages et modèle exporté en ONNX. Les classes du jeu public sont très séparables : les scores parfaits ne constituent pas une validation clinique. C'est un prototype, pas un outil de diagnostic.

`Python` `scikit-learn` `Streamlit` `SQLAlchemy` `ONNX`

[Voir le code](https://github.com/MonsterH-H/Cancerdetesction) &nbsp;&nbsp;&nbsp; [Démonstration, connexion requise](https://cancerdetesction.streamlit.app)

<br/>

<a id="pilotage-des-ventes-et-des-achats"></a>

### $\color{#2F81F7}\textsf{Pilotage des ventes et des achats}$

**Des indicateurs définis une seule fois dans un modèle en étoile**

Sans définitions communes, chacun recalcule les indicateurs à sa façon.

Consolidation des sources, modèle en étoile et rapports par canal, produit, client et région.

> 29 mesures DAX, quatre relations actives, 2 540 ventes, 2 507 achats et quatre pages avec 12 visuels.

`Power BI` `DAX` `Power Query` `Excel`

[Voir le code](https://github.com/MonsterH-H/Business-Inteligence)

<br/>

<a id="mvtec-transistor"></a>

### $\color{#2F81F7}\textsf{MVTec Transistor}$

**Repérer des défauts à partir de pièces normales uniquement**

Les défauts industriels sont rares et leur catalogue est incomplet.

Une reproduction de PatchCore qui apprend les motifs normaux et signale les écarts.

> Mémoire d'environ 20 000 patches et cartes de chaleur localisant les zones atypiques. Prototype de recherche.

`TensorFlow` `EfficientNet-B0` `OpenCV` `scikit-learn`

[Voir le code](https://github.com/MonsterH-H/mvtec-transistor)

<br/>

<a id="prompt-engineering-lab"></a>

### $\color{#0F9D8A}\textsf{Prompt Engineering Lab}$

**Mesurer ce que coûte réellement une meilleure consigne**

Il est difficile de savoir si une consigne plus précise améliore la réponse ou consomme seulement plus de texte.

Une comparaison côte à côte entre une demande simple et la même tâche formulée avec une technique choisie.

> Six techniques, cinq tâches prédéfinies et un comptage des tokens en temps réel. La qualité reste jugée par l'utilisateur.

`React 19` `Vite` `API Claude`

[Voir le code](https://github.com/MonsterH-H/prompt-engineering-lab)

<br/>

<a id="produits"></a>

## $\color{#8B5CF6}\textsf{Produits web et mobiles}$

<a id="postula"></a>

### $\color{#8B5CF6}\textsf{Postula}$

**Deux pipelines séparés : sa carrière et sa prospection commerciale**

Mélanger candidatures et prospection rend difficile de savoir quelle action sert quel objectif.

Un espace Carrière (CV, offres, candidatures) et un espace Commercial (prospects, campagnes, missions), avec une réception multicanale. Les envois demandent les consentements requis.

> La CI indique 1 825 tests réussis et vérifie parcours E2E, compilation et migrations. Produit en développement actif.

`Next.js 16` `Prisma` `PostgreSQL` `Auth.js` `Polar` `n8n`

*Code privé.*

<br/>

<a id="buildingsense"></a>

### $\color{#8B5CF6}\textsf{BuildingSense}$

**Chantiers, budgets, équipes et matériel dans une seule application**

Des informations dispersées dans des fichiers et des échanges sont difficiles à consolider.

Un suivi des chantiers, budgets, présences, équipements et documents, avec des droits selon trois rôles.

> Application en ligne avec rapports exportables en PDF.

`React` `Vite` `Supabase` `PostgreSQL` `Recharts` `jsPDF`

[Ouvrir l'application](https://buildingsense.vercel.app/) &nbsp;&nbsp;&nbsp; *Code privé.*

<br/>

<a id="pharma-manager"></a>

### $\color{#8B5CF6}\textsf{Pharma Manager}$

**Anticiper les ruptures de stock en officine**

Des mises à jour manuelles retardent le réassort.

Catalogue, mouvements de stock et ventes par panier avec annulation, alertes de stock bas et export des données.

> Application déployée, API documentée et orchestration Docker.

`Django REST Framework` `React 19` `PostgreSQL` `JWT` `Docker Compose` `Nginx`

[Voir le code](https://github.com/MonsterH-H/pharma-manager) &nbsp;&nbsp;&nbsp; [Application, connexion requise](https://pharma-manager-sigma.vercel.app/)

<br/>

<a id="pharmaflow"></a>

### $\color{#8B5CF6}\textsf{Pharmaflow}$

**Suivre une ordonnance, du téléphone du patient au comptoir**

Le patient doit connaître l'état de sa demande et la pharmacie y répondre sans perdre le fil.

Envoi d'une photo, choix d'une pharmacie, suivi du statut, QR code, abonnements professionnels et notifications.

> Application mobile de 22 écrans avec inscription par OTP et recherche géolocalisée.

`Spring Boot` `PostgreSQL` `Flutter` `React` `Twilio` `Firebase Cloud Messaging`

[Voir l'application mobile](https://github.com/MonsterH-H/pharmaflow_mobile) &nbsp;&nbsp;&nbsp; *Backend et web privés.*

<br/>

<a id="academie-amdrh"></a>

### $\color{#8B5CF6}\textsf{Académie AMDRH}$

**Formation au handball avec certificats vérifiables**

Sans historique central, il est difficile de savoir quelle compétence a été validée.

Cours, quiz, parcours, messagerie, forum et certificats PDF vérifiables par QR code.

> 72 routes API, 30 modèles de données, cinq rôles et plus de 40 permissions.

`Next.js` `PostgreSQL` `Prisma` `NextAuth` `Socket.IO`

[Voir le code](https://github.com/MonsterH-H/amdrh-academy) &nbsp;&nbsp;&nbsp; [Application](https://amdrhacademy.vercel.app/)

<br/>

<a id="schoolgest"></a>

### $\color{#8B5CF6}\textsf{SchoolGest}$

**Un établissement scolaire, trois espaces, une seule source d'information**

Administration, enseignants et élèves travaillent avec des informations éparpillées.

Inscriptions, emplois du temps, devoirs, présences et évaluations, avec un portail par rôle en arabe et en anglais.

> 117 points d'accès API, contrat OpenAPI et exports PDF et CSV.

`Spring Boot` `JPA` `PostgreSQL` `Angular 19` `JWT` `Docker Compose`

[Backend](https://github.com/MonsterH-H/SchoolGest-backend) &nbsp;&nbsp;&nbsp; [Frontend](https://github.com/MonsterH-H/SchoolGest-frontend)

<br/>

<a id="backend"></a>

## $\color{#D9730D}\textsf{Backend et systèmes}$

<a id="alphaengine"></a>

### $\color{#D9730D}\textsf{AlphaEngine}$

**Aucun ordre ne part sans contrôle du risque**

Il faut distinguer sans ambiguïté la démonstration de l'argent réel et bloquer les ordres hors règles.

Des adaptateurs Binance et Alpaca qui séparent les environnements, et une Risk Gate déterministe avant chaque envoi.

> 73 routes API, six stratégies, sept méthodes de dimensionnement, 214 tests unitaires et une CI à six jobs. Aucun rendement financier n'est revendiqué.

`Next.js 16` `TypeScript` `Prisma` `Docker` `GitHub Actions`

*Code privé.*

<br/>

<a id="fleetopti-ai"></a>

### $\color{#D9730D}\textsf{FleetOpti AI}$

**Sortir les modèles de maintenance du notebook**

Un modèle n'aide à anticiper les pannes que si le logiciel de flotte peut l'appeler.

Des modèles de maintenance et d'émissions exportés en ONNX et reliés au suivi des positions, événements et règles métier.

> Inférence exécutée directement dans le backend Java.

`Spring Boot` `ONNX Runtime` `PostgreSQL` `PostGIS` `Kafka Streams` `WebSocket` `Drools`

[Voir la partie machine learning](https://github.com/MonsterH-H/fleetopti_ml) &nbsp;&nbsp;&nbsp; *Backend privé.*

<br/>

<a id="e-vignette-maroc"></a>

### $\color{#D9730D}\textsf{E-Vignette Maroc}$

**De la demande du citoyen au document à QR code**

Citoyens, agents et administration doivent suivre et contrôler les mêmes dossiers.

Réalisé chez BITS à Casablanca : trois espaces, calcul du tarif, rappels, signalements et journal d'audit.

> API documentée et conteneurisée. Le paiement est simulé.

`Spring Boot` `Spring Security` `JWT` `PostgreSQL` `Angular` `Docker`

*Code privé.*

<br/>

<a id="servicediscovery"></a>

### $\color{#D9730D}\textsf{ServiceDiscovery}$

**Des services qui se trouvent sans adresse écrite en dur**

Un changement de port ou de machine peut rompre la communication entre services.

Un registre Eureka, une API Gateway et des appels OpenFeign, avec une base par service.

> Quatre modules Maven et 14 endpoints. Démonstration pédagogique.

`Spring Boot` `Spring Cloud` `Eureka` `OpenFeign`

[Voir le code](https://github.com/MonsterH-H/ServiceDiscovery)

<br/>

---

<a id="contact"></a>

<div align="center">

## Travaillons ensemble

Un projet data, une intégration d'IA ou un produit à mettre en ligne ?

**[handytsoka89@gmail.com](mailto:handytsoka89@gmail.com)**

D'autres travaux sont à découvrir dans [mes dépôts GitHub](https://github.com/MonsterH-H?tab=repositories).

</div>
