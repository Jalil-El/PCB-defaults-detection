# Détection automatique de défauts sur circuits imprimés (PCB)
Projet de Master — Traitement d’image & Vision par Ordinateur  
Auteur : **EL BOUGHDADI Abdeljalil**

---

## Description du projet

Ce projet présente une méthode complète de **détection automatique de défauts visuels sur les circuits imprimés (PCB)** en combinant :

- des techniques classiques de **vision par ordinateur**,  
- de la **morphologie mathématique**,  
- et une approche alternative utilisant un **réseau de neurones convolutionnel (CNN)**.

L’objectif est de déterminer automatiquement si un PCB est **bon** ou **défectueux** en comparant une image test avec une **image de référence (“Golden Image”)** représentant un PCB sans défaut.

---

## Pipeline complet de la méthode classique (Vision par ordinateur)

### 1. **Prétraitement**
- Conversion en niveaux de gris  
- Filtrage Gaussien  
- Alignement optionnel des images  

### 2. **Image de différence**
\[
D(x,y) = |R(x,y) - T(x,y)|
\]

### 3. **Segmentation par seuillage d’Otsu**
Détermination automatique du seuil optimal séparant fond / défauts.

### 4. **Morphologie mathématique**
- Ouverture : suppression du bruit  
- Fermeture : consolidation des régions détectées  

### 5. **Extraction des contours**
Les zones restantes sont identifiées comme défauts après filtrage par aire.

### 6. **Décision finale**
- Aucun défaut détecté → **PCB BON**
- Au moins un défaut détecté → **PCB DÉFECTUEUX**

---

## Pipeline CNN (méthode avancée)

Une seconde méthode utilise un **CNN MobileNetV2** entraîné sur un dataset pseudo-étiqueté automatiquement avec la méthode précédente.

Le modèle apprend ensuite à classer directement une image en :

- `good`
- `defect`

---


