# 🖼️ TP1 - Computer Vision
## Traitement d'Images avec OpenCV

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![Colab](https://img.shields.io/badge/Google-Colab-orange.svg)](https://colab.research.google.com/)

---

## 📋 Description

Ce projet est un **Travail Pratique** de Computer Vision qui couvre les fondamentaux du traitement d'images en utilisant **OpenCV** et **Python**. Il comprend **9 exercices pratiques** sur différentes techniques de vision par ordinateur, allant de la manipulation basique des pixels jusqu'aux techniques avancées de rehaussement d'images.

---

## 📁 Structure du Projet

```
TP-ComputerVision/
├── 📓 TP1_ComputerVision_Complet.ipynb   # Notebook principal (9 exercices)
├── 📂 images/                             # Dossier des images (70 fichiers)
│   ├── hilton.jpeg          # Exercice 1 - Surveillance
│   ├── download.png         # Exercice 2 - Feu tricolore
│   ├── Volleyball.jpeg      # Exercice 3 - Sport (dessin)
│   ├── rot.jpg              # Exercice 4 - Image inclinée
│   ├── candy.jpg            # Exercice 5 - Produit e-commerce
│   ├── marsface.jpg         # Exercice 6 - Imagerie satellite
│   ├── londonxmas.jpeg      # Exercice 7 - Photo de nuit
│   ├── lourve_noise.jpg     # Exercice 8 - Image avec bruit
│   ├── flowers.jpeg         # Exercice 8 - Démonstration bruit
│   ├── oxfordlibrary.jpeg   # Exercice 9 - CLAHE
│   └── ...                  # Autres images du cours
├── 📂 1-Images_Basics_NBs/               # Notebooks de référence du cours
└── 📄 README.md
```

---

## 🔧 Prérequis

| Package | Version | Installation |
|---------|---------|--------------|
| Python | 3.x | - |
| OpenCV | 4.x | `pip install opencv-python-headless` |
| NumPy | ≥1.20 | `pip install numpy` |
| Matplotlib | ≥3.5 | `pip install matplotlib` |
| gdown | latest | `pip install gdown` |

---

## 🚀 Utilisation

### Option 1 : Google Colab (Recommandé)

1. **Préparer les images**
   ```bash
   # Compresser le dossier images
   zip -r images.zip images/
   ```

2. **Uploader sur Google Drive**
   - Glisser `images.zip` dans votre Drive
   - Récupérer l'ID du fichier (dans l'URL après `/d/`)

3. **Configurer le notebook**
   - Remplacer `1VOTRE_FILE_ID_ICI` par l'ID de votre fichier
   - Exécuter toutes les cellules

### Option 2 : Jupyter Local

```bash
# Cloner ou télécharger le projet
cd TP-ComputerVision

# Installer les dépendances
pip install opencv-python-headless numpy matplotlib

# Lancer Jupyter
jupyter notebook TP1_ComputerVision_Complet.ipynb
```

---

## 📚 Exercices

| # | Exercice | Techniques | Image |
|:-:|----------|------------|-------|
| 1 | **Niveaux de Gris** | `cv2.cvtColor`, `cv2.minMaxLoc` | `hilton.jpeg` |
| 2 | **Espaces de Couleurs** | HSV, `cv2.inRange`, masques | `download.png` |
| 3 | **Dessin sur Images** | `cv2.rectangle`, `cv2.arrowedLine`, `cv2.putText` | `Volleyball.jpeg` |
| 4 | **Transformations** | Hough Lines, `cv2.getRotationMatrix2D`, `cv2.warpAffine` | `rot.jpg` |
| 5 | **Redimensionnement** | `cv2.resize`, interpolations (NEAREST, LINEAR, CUBIC, LANCZOS4) | `candy.jpg` |
| 6 | **Histogrammes** | `cv2.calcHist`, `cv2.equalizeHist`, seuillage Otsu | `marsface.jpg` |
| 7 | **Rehaussement** | Correction gamma, `cv2.convertScaleAbs` | `londonxmas.jpeg` |
| 8 | **Convolutions** | `cv2.GaussianBlur`, `cv2.filter2D`, `cv2.medianBlur` | `lourve_noise.jpg` |
| 9 | **CLAHE** | `cv2.createCLAHE`, espace LAB | `oxfordlibrary.jpeg` |

---

## 🎯 Concepts Clés Abordés

### 🔹 Manipulation des Couleurs
- Conversion BGR → RGB → Grayscale → HSV
- Segmentation par couleur avec masques

### 🔹 Transformations Géométriques
- Rotation et translation
- Redimensionnement avec différentes interpolations
- Recadrage (cropping)

### 🔹 Analyse d'Histogrammes
- Visualisation des distributions de pixels
- Égalisation pour améliorer le contraste
- Seuillage automatique (Otsu)

### 🔹 Filtrage et Convolution
- Flou gaussien pour réduction du bruit
- Filtre de netteté (sharpening kernel)
- Filtre médian pour bruit sel et poivre

### 🔹 Rehaussement Avancé
- Correction gamma
- CLAHE (Contrast Limited Adaptive Histogram Equalization)

---

## 📊 Résultats Attendus

Chaque exercice produit des visualisations comparatives :
- ✅ Images avant/après traitement
- ✅ Histogrammes des distributions de pixels
- ✅ Annotations et marqueurs visuels
- ✅ Analyses quantitatives (positions, valeurs de seuil, etc.)

---

## 📝 Notes Importantes

> ⚠️ **Pour Google Colab** : Les images doivent être téléchargées depuis Drive à chaque nouvelle session.

> 💡 **Conseil** : Exécutez les cellules dans l'ordre pour éviter les erreurs de dépendance.

> 🔧 **Personnalisation** : Les coordonnées du ballon (Exercice 3) peuvent nécessiter un ajustement selon l'image.

---

## 👤 Auteur

**Mouad Dacheikh**



<p align="center">
  <i>Travail réalisé dans le cadre du cours de Computer Vision</i>
</p>
