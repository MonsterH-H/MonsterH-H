<div align="center">

# $\Huge\color{#0F9D8A}\textsf{Handy Christ TSOKA PEME}$

### Data, intelligence artificielle et ingénierie logicielle

Je construis des applications de data et d'IA, de la donnée brute au déploiement.

<br/>

[**handytsoka89@gmail.com**](mailto:handytsoka89@gmail.com)

[LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) &nbsp; · &nbsp; [Portfolio](https://handytsoka.vercel.app/) &nbsp; · &nbsp; [GitHub](https://github.com/MonsterH-H?tab=repositories)

<sub>Casablanca, Maroc</sub>

</div>

---

Je pars d'un besoin métier et je construis la réponse de bout en bout : préparer les données, entraîner ou intégrer les modèles, exposer une API, concevoir l'interface, tester puis déployer. Quand un impact n'a pas été mesuré, je ne l'annonce pas.

<div align="center">

[Savoir-faire](#savoir-faire) &nbsp; · &nbsp; [Études de cas](#etudes) &nbsp; · &nbsp; [Data et LLM](#data) &nbsp; · &nbsp; [Produits](#produits) &nbsp; · &nbsp; [Backend](#backend)

</div>

<a id="savoir-faire"></a>

## $\color{#0F9D8A}\textsf{Savoir-faire}$

**IA générative et RAG**<br/>
Réponses appuyées sur des documents et citées, agents à outils, modèles de langage ancrés dans les calculs, génération multimodale et prompt engineering.<br/>
Azure OpenAI · API Claude · NVIDIA NIM · Google Document AI · pgvector · n8n

**Data et machine learning**<br/>
Préparation des données, indicateurs traçables, prévision, classification, détection d'anomalies et explicabilité.<br/>
Python · pandas · scikit-learn · TensorFlow · OpenCV · SHAP · ONNX · Power BI · DAX · Power Query

**Développement web, mobile et backend**<br/>
Applications complètes avec gestion des rôles, temps réel, paiements et interfaces multilingues.<br/>
TypeScript · Next.js · React · Angular · Flutter · FastAPI · Django · Spring Boot · Kafka · PostgreSQL · Prisma · Supabase · Redis

**DevOps et qualité**<br/>
Intégration continue, conteneurisation, déploiement, contrôles de santé, plan de reprise d'activité et tests jusqu'au parcours complet.<br/>
GitHub Actions · Docker · Docker Compose · Nginx · Pytest · Playwright

**Sécurité**<br/>
Authentification, contrôle des accès et protection des données, avec prise en compte du RGPD.<br/>
JWT · OAuth avec PKCE · 2FA TOTP · RLS · HMAC · AES-256-GCM · Argon2id

---

<a id="etudes"></a>

## $\color{#0F9D8A}\textsf{Études de cas}$

<a id="hesyd-one"></a>

### HESYD-ONE

*Archivage documentaire vérifié et agent qui cite ses sources*

**Le besoin.** Les documents arrivent par plusieurs canaux. Sans historique ni sources, il est difficile de les retrouver ou de prouver qu'une pièce a été archivée sans altération.

**La réponse.** Une plateforme multi-organisations qui reçoit les fichiers par WhatsApp, web et Drive, puis les classe. L'agent répond à partir des fichiers indexés, cite les pièces utilisées et peut produire un livrable.

**Décision clé.** L'archivage est conditionné à la vérification de l'empreinte : recevoir un fichier ne suffit pas à le déclarer archivé.

> **Résultats.** 63 routes API, 14 outils accessibles à l'agent, un test d'isolation entre organisations et des objectifs de reprise après incident (service sous 8 h, perte de données limitée à 24 h).

<sub><b>Technologies</b> &nbsp; Next.js · React · PostgreSQL · Prisma · pgvector · Google Document AI · WhatsApp Cloud API · n8n · Docker</sub>

[Voir le code](https://github.com/MonsterH-H/HESYD-ONE)

<br/>

<a id="aidip"></a>

### AIDIP

*Interroger Microsoft Fabric en langage courant, avec des réponses confrontées aux chiffres*

**Le besoin.** Les équipes métier veulent des réponses sans écrire de DAX, et une interprétation générée par un LLM ne doit pas dépasser ce que les données permettent d'affirmer.

**La réponse.** La question devient une ou plusieurs requêtes DAX, exécutées sur le modèle sémantique. Les droits d'accès aux données sont appliqués par RLS.

**Décision clé.** Les calculs sont exécutés par le modèle sémantique, pas devinés par le LLM. Son interprétation est ensuite comparée aux résultats.

> **Résultats.** Version publique (v3) : 23 pages, 64 composants, 14 entités protégées et un pipeline DAX en sept étapes. Version privée (v4) : espace d'administration de sept pages et exports PDF, PowerPoint éditable et CSV.

<sub><b>Technologies</b> &nbsp; React · Microsoft Fabric · DAX · Azure OpenAI · NextAuth · Microsoft Entra ID · pdf-lib</sub>

[Voir la version publique](https://github.com/MonsterH-H/aidip-generator)

<br/>

<a id="edia"></a>

### EDIA

*Aide à la décision où chaque chiffre peut être retracé*

**Le besoin.** Une direction ne peut pas vérifier une décision fondée sur une réponse d'IA sans calcul traçable.

**La réponse.** Un backend qui ingère les données, calcule les indicateurs, entraîne des modèles de prévision, d'anomalie et de segmentation, propose des scénarios, puis explique les résultats.

**Décision clé.** Séparer le calcul de l'explication : les indicateurs restent déterministes et une graine fixe permet de reproduire les expériences.

> **Résultats.** Plus de 1,6 million de lignes dans deux jeux réels, 7 modèles réutilisables, 64 chemins et 72 opérations d'API, 196 tests réussis et des expériences reproductibles.

<sub><b>Technologies</b> &nbsp; Python · FastAPI · pandas · scikit-learn · Pytest · GitHub Actions · Resend · UploadThing</sub>

*Code privé, démonstration sur demande*

<br/>

<a id="valify"></a>

### Valify

*Réservation engageante : acompte, conditions acceptées et aucun doublon*

**Le besoin.** Un créneau non honoré est du temps perdu, et un agenda classique ne recueille ni engagement ni preuve des conditions.

**La réponse.** Une réservation sans compte client, avec acompte ou empreinte bancaire, règles d'annulation, remboursements et litiges.

**Décision clé.** Empêcher la double réservation dans la base elle-même, et pas seulement dans l'interface.

> **Résultats.** Neuf parcours critiques testés de bout en bout. Le lancement avec de vrais paiements reste à valider.

<sub><b>Technologies</b> &nbsp; Next.js · TypeScript · PostgreSQL · Prisma · Polar · Resend · Playwright</sub>

*Code privé, démonstration sur demande*

<br/>

<a id="omniad-ai"></a>

### OmniAd AI

*Publicités en français, anglais et arabe : texte, image, vidéo et voix off*

**Le besoin.** Une petite équipe produit souvent chaque format séparément puis l'adapte à chaque langue, l'arabe ajoutant l'écriture de droite à gauche.

**La réponse.** Quatre studios et un assistant dans un même produit. Les demandes sont modérées avant génération.

**Décision clé.** Traiter l'échec comme un cas normal : le débit des crédits reste cohérent et le remboursement est prévu.

> **Résultats.** Cinq modèles NVIDIA NIM intégrés, interface en trois langues avec parité des traductions vérifiée et suivi de chaque génération jusqu'au résultat.

<sub><b>Technologies</b> &nbsp; Next.js · React · PostgreSQL · Prisma · NVIDIA NIM · ffmpeg · Redis · UploadThing · Polar</sub>

*Code privé, démonstration sur demande*

<br/>

<a id="data"></a>

## $\color{#0F9D8A}\textsf{Data, machine learning et LLM}$

<a id="smart-startup-aquatech"></a>

### Smart Startup AquaTech

*Trois modèles pour l'aquaculture : qualité de l'eau, prix du poisson, profils de bassins*

**Le besoin.** Projet académique autour d'une startup fictive, AquaSentinel, traitant trois questions distinctes.

**La réponse.** Audit des données, puis classification par Random Forest, régression linéaire, clustering K-Means et inférence par API.

> **Résultats.** Classification : 98,72 % d'accuracy et 98,73 % de F1 macro sur 4 300 observations synthétiques. Prix : MAE de 42,12 TL et R² de 70,07 % sur 2 281 observations. Clustering : silhouette de 0,404 pour les trois groupes imposés. Les données synthétiques ne prouvent pas une performance sur le terrain.

<sub><b>Technologies</b> &nbsp; Python · scikit-learn · FastAPI</sub>

[Voir le code](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH) &nbsp;&nbsp;&nbsp; [Lire le rapport](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH/blob/main/rapport_final/rapport_final_aquatech.pdf)

<br/>

<a id="petola"></a>

### Petola

*Prévoir la production d'un puits et montrer ce qui l'influence*

**Le besoin.** Une estimation seule ne dit pas à l'opérateur quels paramètres pèsent ni ce que donneraient d'autres hypothèses.

**La réponse.** Un modèle à sept paramètres expliqué par SHAP, avec trois scénarios (optimiste, nominal, pessimiste) et des vues d'analyse historique.

> **Résultats.** Jeu de 15 641 observations et tests pytest. Aucun taux de précision n'est annoncé, faute de validation croisée documentée.

<sub><b>Technologies</b> &nbsp; Python · Random Forest · SHAP · Streamlit · Plotly</sub>

[Voir le code](https://github.com/MonsterH-H/Petola) &nbsp;&nbsp;&nbsp; [Démonstration, connexion requise](https://petoladata.streamlit.app)

<br/>

<a id="oncoai-pro"></a>

### OncoAI PRO

*Une estimation de risque qui montre ses facteurs*

**Le besoin.** Une valeur opaque est peu utile pour analyser des paramètres cliniques.

**La réponse.** Une application qui classe 23 variables en trois niveaux de risque, affiche les facteurs analysés et journalise les prédictions.

> **Résultats.** Application de sept pages et modèle exporté en ONNX. Les classes du jeu public sont très séparables : les scores parfaits ne constituent pas une validation clinique. C'est un prototype, pas un outil de diagnostic.

<sub><b>Technologies</b> &nbsp; Python · scikit-learn · Streamlit · SQLAlchemy · ONNX</sub>

[Voir le code](https://github.com/MonsterH-H/Cancerdetesction) &nbsp;&nbsp;&nbsp; [Démonstration, connexion requise](https://cancerdetesction.streamlit.app)

<br/>

<a id="pilotage-des-ventes-et-des-achats"></a>

### Pilotage des ventes et des achats

*Des indicateurs définis une seule fois dans un modèle en étoile*

**Le besoin.** Sans définitions communes, chacun recalcule les indicateurs à sa façon.

**La réponse.** Consolidation des sources, modèle en étoile et rapports par canal, produit, client et région.

> **Résultats.** 29 mesures DAX, quatre relations actives, 2 540 ventes, 2 507 achats et quatre pages avec 12 visuels.

<sub><b>Technologies</b> &nbsp; Power BI · DAX · Power Query · Excel</sub>

[Voir le code](https://github.com/MonsterH-H/Business-Inteligence)

<br/>

<a id="mvtec-transistor"></a>

### MVTec Transistor

*Repérer des défauts à partir de pièces normales uniquement*

**Le besoin.** Les défauts industriels sont rares et leur catalogue est incomplet.

**La réponse.** Une reproduction de PatchCore qui apprend les motifs normaux et signale les écarts.

> **Résultats.** Mémoire d'environ 20 000 patches et cartes de chaleur localisant les zones atypiques. Prototype de recherche.

<sub><b>Technologies</b> &nbsp; TensorFlow · EfficientNet-B0 · OpenCV · scikit-learn</sub>

[Voir le code](https://github.com/MonsterH-H/mvtec-transistor)

<br/>

<a id="prompt-engineering-lab"></a>

### Prompt Engineering Lab

*Mesurer ce que coûte réellement une meilleure consigne*

**Le besoin.** Il est difficile de savoir si une consigne plus précise améliore la réponse ou consomme seulement plus de texte.

**La réponse.** Une comparaison côte à côte entre une demande simple et la même tâche formulée avec une technique choisie.

> **Résultats.** Six techniques, cinq tâches prédéfinies et un comptage des tokens en temps réel. La qualité reste jugée par l'utilisateur.

<sub><b>Technologies</b> &nbsp; React 19 · Vite · API Claude</sub>

[Voir le code](https://github.com/MonsterH-H/prompt-engineering-lab)

<br/>

<a id="produits"></a>

## $\color{#0F9D8A}\textsf{Produits web et mobiles}$

<a id="postula"></a>

### Postula

*Deux pipelines séparés : sa carrière et sa prospection commerciale*

**Le besoin.** Mélanger candidatures et prospection rend difficile de savoir quelle action sert quel objectif.

**La réponse.** Un espace Carrière (CV, offres, candidatures) et un espace Commercial (prospects, campagnes, missions), avec une réception multicanale. Les envois demandent les consentements requis.

> **Résultats.** La CI indique 1 825 tests réussis et vérifie parcours E2E, compilation et migrations. Produit en développement actif.

<sub><b>Technologies</b> &nbsp; Next.js 16 · Prisma · PostgreSQL · Auth.js · Polar · n8n</sub>

*Code privé*

<br/>

<a id="buildingsense"></a>

### BuildingSense

*Chantiers, budgets, équipes et matériel dans une seule application*

**Le besoin.** Des informations dispersées dans des fichiers et des échanges sont difficiles à consolider.

**La réponse.** Un suivi des chantiers, budgets, présences, équipements et documents, avec des droits selon trois rôles.

> **Résultats.** Application en ligne avec rapports exportables en PDF.

<sub><b>Technologies</b> &nbsp; React · Vite · Supabase · PostgreSQL · Recharts · jsPDF</sub>

[Ouvrir l'application](https://buildingsense.vercel.app/) &nbsp;&nbsp;&nbsp; *Code privé*

<br/>

<a id="pharma-manager"></a>

### Pharma Manager

*Anticiper les ruptures de stock en officine*

**Le besoin.** Des mises à jour manuelles retardent le réassort.

**La réponse.** Catalogue, mouvements de stock et ventes par panier avec annulation, alertes de stock bas et export des données.

> **Résultats.** Application déployée, API documentée et orchestration Docker.

<sub><b>Technologies</b> &nbsp; Django REST Framework · React 19 · PostgreSQL · JWT · Docker Compose · Nginx</sub>

[Voir le code](https://github.com/MonsterH-H/pharma-manager) &nbsp;&nbsp;&nbsp; [Application, connexion requise](https://pharma-manager-sigma.vercel.app/)

<br/>

<a id="pharmaflow"></a>

### Pharmaflow

*Suivre une ordonnance, du téléphone du patient au comptoir*

**Le besoin.** Le patient doit connaître l'état de sa demande et la pharmacie y répondre sans perdre le fil.

**La réponse.** Envoi d'une photo, choix d'une pharmacie, suivi du statut, QR code, abonnements professionnels et notifications.

> **Résultats.** Application mobile de 22 écrans avec inscription par OTP et recherche géolocalisée.

<sub><b>Technologies</b> &nbsp; Spring Boot · PostgreSQL · Flutter · React · Twilio · Firebase Cloud Messaging</sub>

[Voir l'application mobile](https://github.com/MonsterH-H/pharmaflow_mobile) &nbsp;&nbsp;&nbsp; *Backend et web privés.*

<br/>

<a id="academie-amdrh"></a>

### Académie AMDRH

*Formation au handball avec certificats vérifiables*

**Le besoin.** Sans historique central, il est difficile de savoir quelle compétence a été validée.

**La réponse.** Cours, quiz, parcours, messagerie, forum et certificats PDF vérifiables par QR code.

> **Résultats.** 72 routes API, 30 modèles de données, cinq rôles et plus de 40 permissions.

<sub><b>Technologies</b> &nbsp; Next.js · PostgreSQL · Prisma · NextAuth · Socket.IO</sub>

[Voir le code](https://github.com/MonsterH-H/amdrh-academy) &nbsp;&nbsp;&nbsp; [Application](https://amdrhacademy.vercel.app/)

<br/>

<a id="schoolgest"></a>

### SchoolGest

*Un établissement scolaire, trois espaces, une seule source d'information*

**Le besoin.** Administration, enseignants et élèves travaillent avec des informations éparpillées.

**La réponse.** Inscriptions, emplois du temps, devoirs, présences et évaluations, avec un portail par rôle en arabe et en anglais.

> **Résultats.** 117 points d'accès API, contrat OpenAPI et exports PDF et CSV.

<sub><b>Technologies</b> &nbsp; Spring Boot · JPA · PostgreSQL · Angular 19 · JWT · Docker Compose</sub>

[Backend](https://github.com/MonsterH-H/SchoolGest-backend) &nbsp;&nbsp;&nbsp; [Frontend](https://github.com/MonsterH-H/SchoolGest-frontend)

<br/>

<a id="backend"></a>

## $\color{#0F9D8A}\textsf{Backend et systèmes}$

<a id="alphaengine"></a>

### AlphaEngine

*Aucun ordre ne part sans contrôle du risque*

**Le besoin.** Il faut distinguer sans ambiguïté la démonstration de l'argent réel et bloquer les ordres hors règles.

**La réponse.** Des adaptateurs Binance et Alpaca qui séparent les environnements, et une Risk Gate déterministe avant chaque envoi.

> **Résultats.** 73 routes API, six stratégies, sept méthodes de dimensionnement, 214 tests unitaires et une CI à six jobs. Aucun rendement financier n'est revendiqué.

<sub><b>Technologies</b> &nbsp; Next.js 16 · TypeScript · Prisma · Docker · GitHub Actions</sub>

*Code privé*

<br/>

<a id="fleetopti-ai"></a>

### FleetOpti AI

*Sortir les modèles de maintenance du notebook*

**Le besoin.** Un modèle n'aide à anticiper les pannes que si le logiciel de flotte peut l'appeler.

**La réponse.** Des modèles de maintenance et d'émissions exportés en ONNX et reliés au suivi des positions, événements et règles métier.

> **Résultats.** Inférence exécutée directement dans le backend Java.

<sub><b>Technologies</b> &nbsp; Spring Boot · ONNX Runtime · PostgreSQL · PostGIS · Kafka Streams · WebSocket · Drools</sub>

[Voir la partie machine learning](https://github.com/MonsterH-H/fleetopti_ml) &nbsp;&nbsp;&nbsp; *Backend privé.*

<br/>

<a id="e-vignette-maroc"></a>

### E-Vignette Maroc

*De la demande du citoyen au document à QR code*

**Le besoin.** Citoyens, agents et administration doivent suivre et contrôler les mêmes dossiers.

**La réponse.** Réalisé chez BITS à Casablanca : trois espaces, calcul du tarif, rappels, signalements et journal d'audit.

> **Résultats.** API documentée et conteneurisée. Le paiement est simulé.

<sub><b>Technologies</b> &nbsp; Spring Boot · Spring Security · JWT · PostgreSQL · Angular · Docker</sub>

*Code privé*

<br/>

<a id="servicediscovery"></a>

### ServiceDiscovery

*Des services qui se trouvent sans adresse écrite en dur*

**Le besoin.** Un changement de port ou de machine peut rompre la communication entre services.

**La réponse.** Un registre Eureka, une API Gateway et des appels OpenFeign, avec une base par service.

> **Résultats.** Quatre modules Maven et 14 endpoints. Démonstration pédagogique.

<sub><b>Technologies</b> &nbsp; Spring Boot · Spring Cloud · Eureka · OpenFeign</sub>

[Voir le code](https://github.com/MonsterH-H/ServiceDiscovery)

<br/>

---

<div align="center">

**Un projet data, une intégration d'IA ou un produit à mettre en ligne ?**<br/>
[Écrivez-moi](mailto:handytsoka89@gmail.com)

</div>
