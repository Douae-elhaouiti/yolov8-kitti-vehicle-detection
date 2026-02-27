# 🚗 Détection d'objets pour véhicules autonomes avec YOLOv8 sur le dataset KITTI

## 📝 Description

Ce projet, réalisé dans le cadre de mon **Master MADA**, vise à développer un modèle de **détection d'objets temps réel** pour la perception routière dans les véhicules autonomes. En utilisant **YOLOv8n** (You Only Look Once, version nano) et le dataset **KITTI Vision Benchmark**, l'objectif est de concevoir une solution **légère, rapide et précise**, capable de remplacer l'humain dans la détection des obstacles et la compréhension de l'environnement routier.

La vision par ordinateur joue un rôle clé dans la sécurité des véhicules autonomes en offrant une perception fiable et instantanée, dépassant les limites physiologiques humaines (temps de réaction, distraction, angles morts, etc.).

## 🎯 Objectifs

- Maîtriser l'ensemble du pipeline de traitement : du dataset brut au modèle déployable.
- Entraîner un modèle YOLOv8n sur le dataset KITTI (8 classes routières).
- Obtenir un modèle performant, léger et temps réel, adapté à l'embarqué.
- Analyser les performances par classe et identifier les limites.
- Fournir un code reproductible et documenté.

## 📊 Dataset : KITTI Vision Benchmark

- **Nombre d'images** : 7 481 (train + val)
- **Split** : 90% entraînement (6 732), 10% validation (749)
- **Classes** : 8 (Car, Van, Truck, Pedestrian, Person_sitting, Cyclist, Tram, Misc)
- **Annotations** : Boîtes 2D au format YOLO
- **Caractéristiques** : Routes urbaines, rurales et autoroutes, conditions variées.

## 🧠 Méthodologie

1. **Prétraitement des données** :
   - Conversion des annotations KITTI au format YOLO (fichiers `.txt` par image).
   - Création d'un fichier `kitti.yaml` décrivant les classes et les chemins.

2. **Modèle** :
   - YOLOv8n (3,2 millions de paramètres) pré-entraîné sur COCO.
   - Fine-tuning avec transfer learning pour accélérer la convergence.

3. **Entraînement** :
   - Optimiseur AdamW (learning rate auto-sélectionné : 0,000833).
   - Augmentations : Blur (1%), ToGray (1%), CLAHE (1%).
   - Batch size : 16, images redimensionnées à 640×640.
   - Early stopping avec patience de 3 époques.
   - 10 époques d'entraînement sur CPU (Intel Xeon, 90ms/image).

4. **Évaluation** :
   - Métriques : mAP@50, mAP@50-95, précision, rappel.
   - Validation finale sur GPU Tesla T4 (749 images, 3 982 instances).

5. **Visualisations** :
   - Courbes de loss et métriques (`results.png`).
   - Matrice de confusion (`confusion_matrix.png`).
   - Distribution des classes (`labels.jpg`).
   - Courbes Precision-Recall et F1-score.
   - 20 prédictions visuelles sur images test.

## 📈 Résultats

### Progression de l'entraînement (10 époques)

| Époque | mAP@50 | mAP@50-95 | Précision | Rappel | box_loss |
|--------|--------|-----------|-----------|--------|----------|
| 1      | 27,1%  | 15,0%     | 54%       | 20%    | 1,46     |
| 5      | 52,8%  | 31,8%     | 66%       | 45%    | 1,17     |
| 9      | 66,7%  | 42,0%     | 63%       | 62%    | 1,02     |
| 10     | **67,8%** | **43,2%** | **69,8%** | **62%** | **0,99** |

📈 **Gain : +152% de mAP@50 en 10 époques**

### Performances par classe (validation GPU T4)

| Classe         | Instances | mAP@50 | Précision | Rappel |
|----------------|-----------|--------|-----------|--------|
| Car            | 2823      | **87,7%** | 86,7%     | 78,4%  |
| Truck          | 121       | **84,9%** | 86,6%     | 74,4%  |
| Tram           | 62        | 79,6%     | 57,0%     | 80,6%  |
| Van            | 261       | 73,1%     | 81,6%     | 59,4%  |
| Pedestrian     | 468       | 67,9%     | 83,4%     | 56,2%  |
| Cyclist        | 149       | 58,3%     | 70,2%     | 50,6%  |
| Person_sitting | 20        | 50,5%     | 46,8%     | 50,0%  |
| Misc           | 78        | 44,1%     | 71,8%     | 30,8%  |

**mAP@50 global : 68,3%**  
**Vitesse d'inférence** : 2,3 ms/image sur GPU Tesla T4 → **500 FPS** (temps réel)  
**Taille du modèle** : 6,2 Mo (`best.pt`)

## 🔍 Limitations identifiées

- **Déséquilibre des classes** : Les classes rares (Misc, Person_sitting) sont sous-représentées → performances plus faibles.
- **Entraînement court** : Seulement 10 époques sur CPU (90 ms/image) ; un entraînement plus long sur GPU améliorerait les scores.
- **Conditions météo** : Dataset KITTI majoritairement capturé par beau temps ; non testé sur pluie, nuit ou brouillard.
- **Occultations** : Quelques erreurs sur objets partiellement masqués.

## 🚀 Perspectives d'amélioration

- **Entraînement prolongé** : 50-100 époques sur GPU pour viser **75%+ mAP**.
- **Modèle plus puissant** : Passage à YOLOv8m (11M params) pour gagner en précision.
- **Augmentations avancées** : Mosaic, Mixup, oversampling pour les classes rares.
- **Fine-tuning ciblé** : Sur conditions dégradées (nuit/pluie) avec dataset BDD100K.
- **Optimisation déploiement** : Export ONNX/TensorRT pour embarqué (Jetson Nano, Raspberry Pi).
- **Tracking vidéo** : Intégration de BoT-SORT pour le suivi d'objets.
