# Analyse des Ventes E-Commerce Olist – Python & Power BI

Projet d'analyse end-to-end d'un dataset réel de 100 000+ commandes e-commerce (2016–2018), combinant exploration Python et tableau de bord Power BI.

## Objectif

Analyser les données de la marketplace brésilienne Olist pour répondre à des questions business clés :

- 💰 Quel est le chiffre d'affaires total ?
- 📈 Les ventes augmentent-elles avec le temps ?
- 🏆 Quels produits se vendent le mieux ?
- 😊 Les clients sont-ils satisfaits ?
- ⏱ Les livraisons sont-elles rapides ?
- 🌍 D'où viennent les clients ?

## KPIs découverts (Phase 1)

| Indicateur | Valeur |
|---|---|
| Commandes totales | 99 441 |
| Taux de livraison | 97% |
| Chiffre d'affaires | 15 843 553 R$ |
| Note moyenne clients | 4.09 / 5 |
| Panier moyen | 154.10 R$ |
| Nombre de vendeurs | 3 095 |
| Clients uniques | 96 096 |

## Technologies

- **Python** – Pandas, Matplotlib, Seaborn
- **Jupyter Notebook** – Exploration et nettoyage des données
- **Power BI** – Dashboard interactif (Phase 3)
- **Power Query** – ETL et fusion des tables

## Structure du projet

```
ecommerce-olist-analytics/
├── 01_exploration.ipynb    # Phase 1 : exploration des 9 fichiers
├── 02_cleaning.ipynb       # Phase 2 : nettoyage et transformation (à venir)
├── 03_analysis.ipynb       # Phase 3 : analyses et visualisations (à venir)
├── powerbi/
│   └── dashboard.pbix      # Dashboard Power BI (à venir)
├── reports/
│   └── dashboard_preview.png
└── .gitignore
```

## Dataset

Dataset non inclus dans ce repo (trop volumineux).

Télécharger ici → [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Une fois téléchargé, placer les 9 fichiers CSV dans un dossier `data/raw/`.

## Phases du projet

- ✅ **Phase 1** – Exploration des 9 fichiers CSV
- 🔄 **Phase 2** – Nettoyage et transformation des données (En cours)
- ⏳ **Phase 3** – Dashboard Power BI

## Auteur

**Khaled SAROUKOU** – [LinkedIn](https://www.linkedin.com/in/khaled-saroukou) – [GitHub](https://github.com/KhalidOLA4783)
