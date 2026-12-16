# 📊 Tableau de bord du Secrétaire Général – Power BI

Tableau de bord de pilotage conçu avec **Power BI** pour un Secrétariat Général (contexte : Wilaya de Casablanca, données au 31/12/2025).
Il rassemble sur une seule page les indicateurs clés permettant au décideur de suivre l'activité administrative en quelques secondes.

---

## 🖼️ Aperçu

![Aperçu du tableau de bord](images/apercu-dashboard.png)

<!-- Ajoute ici d'autres captures si tu en as -->
<!-- ![Détail des indicateurs](images/indicateurs.png) -->
<!-- ![Modèle de données](images/modele-donnees.png) -->

---

## 🎯 Contexte et objectif

Les responsables d'un Secrétariat Général doivent répondre rapidement à des questions simples :

- Combien de courriers sont en attente de traitement ?
- Les réclamations sont-elles traitées dans des délais acceptables ?
- Quels projets accusent du retard ?

L'objectif de ce projet est de **centraliser ces informations dans un tableau de bord clair et lisible**, afin de faciliter le suivi et la prise de décision.

---

## 📈 Indicateurs suivis (KPI)

| Indicateur | Description |
|---|---|
| **Courriers en instance** | Nombre de courriers en attente de traitement |
| **Réclamations traitées** | Nombre de réclamations clôturées |
| **Délai courrier** | Délai moyen de traitement des courriers |
| **Délai réclamations** | Délai moyen de traitement des réclamations |
| **Taux d'engagement** | Part des projets/crédits engagés |
| **Projets en retard** | Nombre de projets dépassant leur échéance |

---

## 🛠️ Outils et technologies

- **Power BI Desktop** : conception du rapport et de l'interface
- **DAX** : création des mesures (délais, taux, retards, couleurs dynamiques)
- **Power Query** : import et nettoyage des données
- **Modélisation de données** : organisation des tables et des relations

---

## ⚙️ Travail réalisé

- Import et préparation des données
- Création d'un modèle de données structuré
- Développement de mesures DAX regroupées dans une table `_Mesures`
- Mise en place d'une **mise en forme conditionnelle** (couleurs dynamiques selon l'état des indicateurs)
- Conception d'une interface lisible, pensée pour un public de décideurs

---

## 💡 Compétences démontrées

- Analyse et visualisation de données
- Modélisation de données
- Écriture de mesures DAX
- Design de tableau de bord orienté utilisateur
- Compréhension d'un besoin métier (administration publique)

---

## 📁 Structure du dépôt

```
tableau-de-bord-secretaire-general/
├── README.md
├── dashboard_sg.pbix
└── images/
    ├── apercu-dashboard.png
    └── ...
```

---

## 🚀 Utilisation

1. Télécharger le fichier `.pbix`
2. L'ouvrir avec [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuit)
3. Explorer le rapport et les mesures DAX

> ⚠️ **Note :** les données présentées sont [fictives / anonymisées] et ne reflètent pas des chiffres officiels.

---

## 👩‍💻 Auteure

**Houda Lamrini**
📍 Maroc
🔗 [LinkedIn](https://www.linkedin.com/in/ton-profil) · 📧 ton.email@exemple.com

---

⭐ N'hésitez pas à laisser une étoile ou à me faire un retour si ce projet vous a été utile !
