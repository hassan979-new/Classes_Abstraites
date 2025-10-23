
# 🧮 **Classes Abstraites**

## 📘 Description

Ce document regroupe une série de projets Java illustrant des concepts avancés de la programmation orientée objet :

- Héritage et spécialisation

- Manipulation des class abstraite

- Gestion dynamique de collections

- Calculs spécifiques selon le type d’objet

## 📂 Project Structure
````
projets
├── Entreprise/
│   └── src/
│       └── com/
│           └── example/
│               └── tp/
│                   ├── Employe.java
│                   ├── EmployeHoraire.java
│                   ├── EmployeSalarie.java
│                   ├── Vendeur.java
│                   ├── Entreprise.java
│                   └── Main.java
├── FileSystem/
│   └── src/
│       └── com/
│           └── example/
│               └── tp/
│                   ├── FsItem.java
│                   ├── FileItem.java
│                   ├── Directory.java
│                   ├── FileSystem.java
│                   └── Main.java
└── README.md
````


## ⚙️ Features

### **1.** Entreprise – Gestion des employés et salaires
- Classe abstraite Employe avec méthode calculerSalaire()

- Trois types d’employés :

- EmployeHoraire → salaire = taux × heures

- EmployeSalarie → salaire mensuel fixe

- Vendeur → salaire mensuel + commission

Classe Entreprise :

- Ajout dynamique d’employés

- Affichage des bulletins de paie

- Calcul de la masse salariale totale

### **2.** FileSystem – Système de fichiers hiérarchique
Classe abstraite FsItem avec méthode getSize()

Deux sous-classes :

- FileItem → fichier avec taille

- Directory → dossier contenant des FsItem

Classe FileSystem :

- Ajout d’éléments racines

- Affichage récursif indenté

- Calcul de la taille totale


## 🖥️ Example Execution

### Gestion des employés et salaires : 
- <img width="480" height="504" alt="image" src="https://github.com/user-attachments/assets/ce354084-f153-47ca-b011-80a57cf7f906" />
### Système de fichiers hiérarchique :
- <img width="480" height="504" alt="image" src="https://github.com/user-attachments/assets/e06748a4-917e-4ed6-a529-4caf1c306a49" />
## 💡 Concepts Practiced

- L’utilisation de classes abstraites pour modéliser des comportements génériques

- La spécialisation via l’héritage (extends) pour adapter les calculs ou les affichages

- Le polymorphisme pour manipuler des objets de types variés dans des structures communes

- La gestion dynamique des collections (tableaux extensibles)

- La modélisation hiérarchique et récursive (système de fichiers)
## 🧑‍💻 Author

- 👤 Agouram Hassan
- 🏫 Fondamentaux et Concepts Avancés de la Programmation Java – TP1
- 🎓 Instructor	Mr.LACHGAR
- 📅 23	October 2025
