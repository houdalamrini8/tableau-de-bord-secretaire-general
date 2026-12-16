# 📊 Tableau de bord du Secrétaire Général – Power BI

Tableau de bord de pilotage multi-pages conçu avec **Power BI** pour un Secrétariat Général (contexte : Wilaya de Casablanca, données au 31/12/2025).
Il permet au décideur de suivre en quelques secondes le **courrier**, les **réclamations des citoyens** et les **projets de développement**.

---

## 🖼️ Aperçu

### 1. Synthèse
![Synthèse](images/1-synthese.png)

### 2. Suivi du courrier
![Suivi du courrier](images/2-courrier.png)

### 3. Réclamations des citoyens
![Réclamations](images/3-reclamations.png)

### 4. Projets de développement
![Projets](images/4-projets.png)

---

## 🎯 Contexte et objectif

Un Secrétariat Général doit répondre rapidement à des questions simples :

- Combien de courriers sont en attente, et dans quels services ?
- Les réclamations des citoyens sont-elles traitées dans les délais ?
- Où en sont les projets de développement, et lesquels sont en retard ?

L'objectif est de **centraliser ces informations dans un seul rapport**, avec des seuils d'alerte et des visuels lisibles, pour faciliter le suivi et la prise de décision.

---

## 📈 Indicateurs clés (page Synthèse)

| Indicateur | Valeur | Seuil / objectif | Statut |
|---|---|---|---|
| Courriers en instance | 344 (6,7 % des entrants) | seuil 300 | 🔴 Alerte |
| Délai de réponse courrier | 11,3 j | objectif 10 j | 🔴 Alerte |
| Réclamations traitées | 95,5 % (5 662 en 2025) | seuil 95 % | 🟢 OK |
| Délai réclamations | 12,1 j | – | – |
| Engagement des projets | 78,6 % (1 775,6 sur 2 259,0 MDH) | – | – |
| Projets en retard | 26 sur 120 projets | seuil 20 | 🔴 Alerte |

---

## 🔍 Ce que le tableau de bord révèle

- **Courrier** : le délai de réponse a baissé en 2025 par rapport à 2024, mais reste au-dessus de l'objectif de 10 jours. Le service DCT concentre le plus de courriers en instance (60).
- **Réclamations** : le portail Chikaya est le premier canal de dépôt (45,3 %). Moulay Rachid reçoit le plus de réclamations (894), et la voirie et l'éclairage public arrivent en tête des catégories (1 003).
- **Projets** : l'engagement varie fortement selon les secteurs, de 93,5 % pour l'Éducation à 57,4 % pour le Sport et la jeunesse. 26 projets sont en retard, soit 571,4 MDH de budget concerné.

---

## 🛠️ Outils et technologies

- **Power BI Desktop** : conception du rapport et navigation entre pages
- **Power Query** : import et consolidation de 12 fichiers mensuels, nettoyage des données
- **DAX** : mesures regroupées dans une table `_Mesures` (délais, taux, retards, couleurs dynamiques)
- **Modélisation de données** : tables de faits et de dimensions (services, préfectures, secteurs, mois)

---

## ⚙️ Travail réalisé

- Consolidation et nettoyage des données sources
- Modélisation et création de mesures DAX
- Mise en forme conditionnelle : cartes KPI avec alertes selon des seuils (🔴 alerte / 🟢 OK)
- Titres de graphiques orientés message (par exemple « Le délai de réponse au courrier baisse en 2025 »)
- Navigation entre 4 pages : Synthèse, Courrier, Réclamations, Projets
- Filtres et segments pour explorer les données

---

## 💡 Compétences démontrées

- Analyse et visualisation de données
- Modélisation de données et DAX
- Storytelling avec les données
- Conception d'un tableau de bord orienté décideur
- Compréhension d'un besoin métier (administration publique)

---

## 📁 Structure du dépôt

```
tableau-de-bord-secretaire-general/
├── README.md
└── images/
    ├── 1-synthese.png
    ├── 2-courrier.png
    ├── 3-reclamations.png
    └── 4-projets.png
```

---

> ⚠️ **Note :** les données présentées sont [fictives / anonymisées] et ne reflètent pas des chiffres officiels.

---

## 👩‍💻 Auteure

**Houda Lamrini**
📍 Maroc
🔗 [LinkedIn](www.linkedin.com/in/houda-lamrini-54467239b) · 📧 houdalamrini4@gmail.com

⭐ N'hésitez pas à laisser une étoile ou à me faire un retour !
