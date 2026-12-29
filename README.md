<div align="center">

# Handy Christ TSOKA PEME

**Étudiant ingénieur en Data Science · Casablanca, Maroc**

[Portfolio](https://handytsoka.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) · [E-mail](mailto:handytsoka89@gmail.com)

</div>

---

Je développe des applications de bout en bout, du traitement des données à l’API et à l’interface. Je m’intéresse aux systèmes qui rendent une information exploitable et dont les résultats peuvent être reliés à leurs données et à leurs règles de calcul.

## Projets récents

### Smart Startup AquaTech · modélisation pour l’aquaculture

Projet académique construit autour de trois problèmes de machine learning : évaluer la qualité de l’eau, estimer le prix du poisson et explorer les profils de bassins. Le dépôt documente le parcours complet, de l’audit des données à l’évaluation des modèles, avec notebooks, scripts, API d’inférence et rapport final.

**Classification — qualité de l’eau.** Un Random Forest classe des relevés à partir de 14 variables physico-chimiques. Sur les 4 300 observations synthétiques du projet, le README rapporte 98,72 % d’accuracy et un F1 macro de 98,73 %.

**Régression — prix du poisson.** La régression linéaire estime le prix à partir des caractéristiques du poisson. Sur 2 281 observations, le dépôt rapporte une MAE de 42,12 TL et un R² de 70,07 %.

**Clustering — profils de bassins.** K-Means regroupe les relevés afin d’explorer des profils de bassins. L’exercice imposait trois groupes; le score de silhouette rapporté pour ce choix est de 0,404.

**Mise en pratique.** Le modèle de classification est exposé par une API FastAPI. Le dépôt inclut aussi des scripts d’inférence, des tests et un rapport qui rassemble les trois études.

**Limite à garder en vue.** Les données de classification sont synthétiques et construites à partir de règles. Les scores élevés montrent que le modèle apprend ces données; ils ne prouvent pas qu’il fonctionnerait avec des mesures réelles. Le clustering à trois groupes répond à la consigne du projet et n’est pas présenté comme le meilleur découpage possible. L’API reste un prototype académique.

**Stack.** Python, pandas, scikit-learn, Jupyter, FastAPI, pytest.

[Code source](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH) · [Rapport final](https://github.com/MonsterH-H/SMART_STARTUP_AQUATECH/blob/main/rapport_final/rapport_final_aquatech.pdf)

![Schéma d’architecture du projet AquaTech](https://raw.githubusercontent.com/MonsterH-H/SMART_STARTUP_AQUATECH/main/figures/architecture/A2_architecture_technique.png)

### Postula

**Le problème.** Une recherche d’emploi mobilise plusieurs outils pour le profil, les offres, les candidatures, les documents et les relances. Il devient difficile de garder une vue cohérente de son parcours.

**La réponse.** Postula réunit ces étapes dans un espace de gestion de carrière : profil et CV, découverte d’offres, aide à la priorisation, préparation des candidatures et suivi. Les actions sensibles restent sous le contrôle de la personne; la préparation d’une candidature ne signifie pas qu’elle a été envoyée.

**Stack.** Next.js, React, TypeScript, PostgreSQL, Prisma, Auth.js, worker Bun.

**Accès.** Code privé · produit en développement.

### HESYD-ONE

**Le problème.** Les documents arrivent par plusieurs canaux et doivent être classés, retrouvés et vérifiés. Une réponse automatisée est difficile à contrôler si elle ne renvoie pas aux pièces utilisées.

**La réponse.** HESYD-ONE collecte et organise les documents, confirme l’archivage à partir d’une preuve technique, puis permet de poser des questions avec des réponses reliées aux sources. Les fichiers peuvent aussi être transformés en livrables.

**Stack.** Next.js, TypeScript, PostgreSQL, Prisma, pgvector, Google Document AI.

**Accès.** [Code et documentation](https://github.com/MonsterH-H/HESYD-ONE) · aucune démonstration publique accessible actuellement.

### Valify

**Le problème.** Une réservation non honorée peut immobiliser un créneau sans engagement du client et sans trace claire des conditions acceptées.

**La réponse.** Valify construit un parcours de réservation sans compte client, avec acompte ou empreinte bancaire, règles d’annulation, gestion des disponibilités et suivi des litiges et remboursements.

**Stack.** Next.js, TypeScript, PostgreSQL, Prisma, Polar.

**Accès.** Code privé. Le dépôt signale que la validation de la CI et des intégrations de paiement réelles reste nécessaire avant de présenter le produit comme une mise en production.

### AIDIP

**Le problème.** Les équipes métier veulent interroger un modèle Power BI ou Microsoft Fabric sans écrire elles-mêmes des requêtes DAX. Une réponse générée doit rester ancrée dans les résultats du modèle.

**La réponse.** AIDIP transforme une question en langage courant en requêtes exécutées sur le modèle sémantique, puis construit une analyse à partir des résultats. La plateforme comprend également des graphiques et des exports.

**Stack.** React, Microsoft Fabric, Power BI, DAX, services d’IA configurables.

**Accès.** [Version publique v3](https://github.com/MonsterH-H/aidip-generator). La version plus récente est privée.

### EDIA

**Le problème.** Les indicateurs commerciaux, prévisions et alertes perdent de leur valeur si l’on ne peut pas retracer leur calcul jusqu’aux données sources.

**La réponse.** EDIA importe des données de ventes, calcule des indicateurs déterministes, entraîne des modèles de prévision, d’anomalie et de segmentation, puis présente des scénarios et des explications liées aux résultats calculés.

**Stack.** Python, FastAPI, pandas, scikit-learn.

**Accès.** Code privé.

### OmniAd AI

**Le problème.** Préparer une campagne implique de produire plusieurs formats et de les adapter aux canaux, à la marque et aux langues utilisées.

**La réponse.** OmniAd AI rassemble la création de textes publicitaires, d’images, de vidéos et de voix off, avec des parcours en français, anglais et arabe, y compris l’écriture de droite à gauche.

**Stack.** Next.js, React, PostgreSQL, Prisma, services de génération IA, ffmpeg.

**Accès.** Code privé.

### AlphaEngine

**Le problème.** Un terminal multi-courtiers doit distinguer les environnements de test et les comptes réels, tout en contrôlant le risque avant l’envoi d’un ordre.

**La réponse.** AlphaEngine relie des courtiers compatibles, sépare les environnements et applique des contrôles déterministes avant l’exécution. Le projet ne revendique aucun rendement financier.

**Stack.** Next.js, TypeScript, Prisma, API de courtiers, Docker.

**Accès.** Code privé.

## Autres projets concrets

- [SchoolGest](https://github.com/MonsterH-H/SchoolGest-backend) — portail scolaire avec des espaces adaptés à l’administration, aux enseignants et aux élèves; API Spring Boot, interface Angular et PostgreSQL. [Interface web](https://github.com/MonsterH-H/SchoolGest-frontend)
- [Académie AMDRH](https://github.com/MonsterH-H/amdrh-academy) — plateforme de cours, quiz et certificats pour la formation au handball. [Application](https://amdrhacademy.vercel.app/)
- [Pharma Manager](https://github.com/MonsterH-H/pharma-manager) — gestion de catalogue, ventes et alertes de stock; l’application en ligne demande une connexion.
- [Business Intelligence](https://github.com/MonsterH-H/Business-Inteligence) — modèle Power BI pour explorer les ventes et les achats.
- [MVTec Transistor](https://github.com/MonsterH-H/mvtec-transistor) — étude académique de détection d’anomalies dans des images industrielles.

D’autres dépôts publics sont disponibles dans [mes repositories GitHub](https://github.com/MonsterH-H?tab=repositories). Les projets dont le code est privé sont signalés comme tels; aucune démonstration publique n’est sous-entendue.

---

[Portfolio](https://handytsoka.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/handy-christ-peme-tsoka-797329272) · [handytsoka89@gmail.com](mailto:handytsoka89@gmail.com)


