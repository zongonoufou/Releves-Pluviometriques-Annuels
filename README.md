```markdown
# 🌡️ Analyse de Données Climatiques avec NumPy

Ce projet illustre la manipulation et l'analyse de données climatiques multidimensionnelles à l'aide de la bibliothèque **NumPy** en Python. Il simule et analyse des températures pour plusieurs villes du Burkina Faso observées sur une semaine complète à différents moments de la journée.

---

## 🎯 **Objectifs Pédagogiques**

- **Comprendre** la manipulation de tableaux NumPy multidimensionnels
- **Appliquer** des calculs statistiques sur des données climatiques simulées
- **Maîtriser** le slicing, l'indexation et les opérations vectorisées
- **Analyser** et comparer des données selon différents critères temporels et géographiques
- **Convertir** des données multidimensionnelles en format tabulaire

---

## 📊 **Structure des Données**

### **Dimensions du Tableau 3D**
```
(5, 7, 3) = (Villes, Jours, Moments)
```

### **Représentation Conceptuelle**
```
Villes (5) → [Ouagadougou, Bobo-Dioulasso, Koudougou, Ouahigouya, Dori]
    ↓
Jours (7) → [Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi, Dimanche]
    ↓
Moments (3) → [Matin, Midi, Soir]
```

### **Visualisation du Tableau 3D**
```
           Matin  Midi  Soir        Matin  Midi  Soir        ...
Lundi     [  25    32    28  ]     [  26    33    29  ]     ...
Mardi     [  26    33    29  ]     [  27    34    30  ]     ...
Mercredi  [  27    34    30  ]     [  28    35    31  ]     ...
...          ...   ...   ...          ...   ...   ...        ...

Ouagadougou                     Bobo-Dioulasso
```

---

## 🏙️ **Villes Étudiées**

| Ville | Région | Caractéristique Climatique |
|-------|--------|----------------------------|
| **Ouagadougou** | Centre | Capitale, climat typique |
| **Bobo-Dioulasso** | Sud-ouest | Plus humide, légèrement plus frais |
| **Koudougou** | Centre-ouest | Zone intermédiaire |
| **Ouahigouya** | Nord | Zone sahélienne, plus chaud |
| **Dori** | Nord-est | Zone sahélienne extrême, amplitudes thermiques importantes |

---

## 📅 **Période d'Observation**

- **7 jours** : Semaine complète (Lundi à Dimanche)
- **3 moments quotidiens** :
  - **Matin** (6h-10h) : Températures fraîches
  - **Midi** (12h-14h) : Pic de chaleur
  - **Soir** (18h-20h) : Refroidissement progressif

---

## 🔧 **Analyses Réalisées**

### **1. Température Moyenne par Ville** 📍
```python
# Calcul de la moyenne sur les dimensions Jours et Moments
moyenne_par_ville = temperatures.mean(axis=(1, 2))
```
- **Objectif** : Identifier les villes les plus chaudes/froides en moyenne
- **Méthode** : Agrégation sur 2 dimensions (jours et moments)

### **2. Température Moyenne par Moment** ⏰
```python
# Moyenne sur les dimensions Villes et Jours
moyenne_par_moment = temperatures.mean(axis=(0, 1))
```
- **Objectif** : Comprendre le cycle thermique quotidien
- **Résultat attendu** : Midi > Soir > Matin

### **3. Température Maximale Absolue** 🔥
```python
temp_max = temperatures.max()
indice_max = np.unravel_index(temperatures.argmax(), temperatures.shape)
```
- **Objectif** : Identifier le pic de chaleur extrême
- `np.unravel_index` : Convertit un index plat en indices multidimensionnels

### **4. Comparaison Semaine/Week-end** 📅
```python
# Jours de semaine : indices 0-4 (Lundi à Vendredi)
semaine = temperatures[:, :5, :].mean()
# Weekend : indices 5-6 (Samedi et Dimanche)
weekend = temperatures[:, 5:, :].mean()
```
- **Objectif** : Analyser l'impact de l'activité humaine sur les températures

### **5. Jours avec Midi > 35°C** 🌡️
```python
jours_chauds = temperatures[:, :, 1] > 35  # Index 1 = Midi
```
- **Objectif** : Identifier les journées de canicule
- **Résultat** : Tableau booléen 5×7 (Villes × Jours)

### **6. Températures Matinales Comparées** 🌅
```python
matin_ouaga_bobo = temperatures[[0, 1], :, 0]  # Index 0 = Matin
```
- **Objectif** : Comparer les températures matinales de deux villes spécifiques
- **Slicing avancé** : Sélection multiple d'indices

### **7. Amplitude Thermique Moyenne** 📈
```python
amplitudes = temperatures.max(axis=2) - temperatures.min(axis=2)
amplitudes_moyennes = amplitudes.mean(axis=1)
```
- **Objectif** : Mesurer la variabilité thermique quotidienne par ville
- **Calcul** : (Max quotidien) - (Min quotidien) moyenné sur la semaine

### **8. Transformation en Format Tabulaire** 📋
```python
# Conversion 3D → 2D
donnees_tabulaires = temperatures.reshape(5, 21)
```
- **Objectif** : Préparer les données pour export ou analyse statistique
- **Structure** : 5 lignes (villes) × 21 colonnes (7 jours × 3 moments)

---

## 🛠️ **Technologies Utilisées**

- **Python 3.8+**
- **NumPy 1.21+** - Calcul scientifique et manipulation de tableaux
- Aucune dépendance externe supplémentaire nécessaire

---

## 🚀 **Installation et Exécution**

### **Prérequis**
```bash
# Vérifier l'installation de Python
python --version

# Installer NumPy si nécessaire
pip install numpy
```

### **Exécution du Script**
```bash
# Cloner le dépôt
git clone https://github.com/zongonoufou/analyse-donnees-climatiques.git
cd analyse-donnees-climatiques

# Exécuter le script principal
python analyse_temperatures.py
```

