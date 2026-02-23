# 🩺 Économétrie Appliquée : Les Déterminants de l'État de Santé

![Économétrie](https://img.shields.io/badge/Econometrics-Data_Analysis-150458?style=for-the-badge)
![Santé Publique](https://img.shields.io/badge/Public_Health-EU_SILC-008000?style=for-the-badge)

> **Projet Universitaire - Université Paris II Panthéon-Assas**

---

## 🎯 Introduction et Problématique

Selon l'INSEE (2021), environ 68% des Français déclarent être en bonne ou très bonne santé. Cette perception subjective est un facteur déterminant qui influence directement les comportements de prévention et l'accès aux soins.

Ce projet d'économétrie appliquée vise à analyser de manière rigoureuse les facteurs déterminants de la santé perçue par les individus : quels sont les rôles respectifs des facteurs socio-économiques et des comportements individuels ?

---

## 📊 Données Utilisées

L'étude est réalisée sur des **données en coupe transversale** (analysant des individus à un moment donné). 
La base de données exploitée provient de l'enquête européenne **« Statistiques sur les Ressources et les Conditions de Vie » (EU-SILC)**, menée conjointement par EUROSTAT et l'INSEE.

---

## ⚙️ Méthodologie et Modélisation

Pour capturer au mieux les nuances de la variable expliquée (l'état de santé perçu), l'analyse s'articule autour de deux modèles économétriques :

1. **Modèle Binaire :** Cherche à expliquer la probabilité qu'un individu déclare être en "bonne" ou "mauvaise" santé.
2. **Modèle Ordonné :** Approfondit l'analyse en utilisant une échelle plus fine de l'état de santé, allant de "mauvaise" à "très bonne santé".

---

## 📈 Résultats et Interprétations

L'analyse économétrique met en évidence plusieurs facteurs déterminants dans la perception de la santé :

### 🟢 Facteurs ayant un effet positif significatif
* **Le Revenu & l'Éducation :** Ces variables influencent positivement la perception de la santé, ce qui s'explique par un meilleur accès aux soins et une meilleure alimentation.
* **La Pratique Sportive :** Fortement associée à une meilleure perception de la santé grâce à ses bénéfices physiques et psychologiques.

### 🔴 Facteurs ayant un effet négatif significatif
* **L'Âge :** Effet négatif naturel sur l'état de santé déclaré.
* **L'IMC (Indice de Masse Corporelle) :** Les individus en situation de surpoids ou d'obésité sont significativement moins susceptibles de déclarer une bonne santé.
* **Le Tabagisme :** Réduit fortement la probabilité d'être en bonne santé, confirmant la littérature médicale existante.

### ⚪ Facteurs non-significatifs
* **Le Sexe :** N'a pas d'effet significatif sur la probabilité de déclarer une bonne santé dans notre modèle (confirmant l'analyse descriptive préalable).
* **L'État Matrimonial :** Aucun impact significatif identifié, suggérant que ce lien dépend probablement d'autres variables omises ou croisées.

---
*En conclusion, ces résultats soulignent l'importance cruciale des facteurs socio-économiques et des comportements individuels dans l'amélioration des politiques de santé publique.*
