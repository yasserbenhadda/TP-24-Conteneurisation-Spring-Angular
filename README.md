# TP24 - Smart Home Application

Une application complète de gestion de maison intelligente (Smart Home), construite avec une architecture microservices conteneurisée. Ce projet permet de gérer des appareils électroniques via une interface web moderne.

## 🛠️ Stack Technique

*   **Backend**: Java 17, Spring Boot 3.1.5 (Spring Data JPA, Spring Data REST)
*   **Frontend**: Angular
*   **Base de Données**: MySQL 8.0
*   **Conteneurisation**: Docker & Docker Compose
*   **Administration DB**: phpMyAdmin

## 🏗️ Architecture & Services

Le projet est composé de plusieurs services orchestrés via Docker Compose :

| Service | Description | Port Docker | Port Hôte (Accès) |
| :--- | :--- | :--- | :--- |
| **mysql** | Base de données relationnelle persistante. | 3306 | `3307` |
| **backend** | API REST Spring Boot pour la logique métier. | 8085 | `8085` |
| **frontend** | Interface utilisateur Angular. | 80 | `80` |
| **phpmyadmin** | Interface web pour gérer la base de données MySQL. | 80 | `8081` |

## 🚀 Installation et Démarrage

### Prérequis
*   Docker Desktop installé et lancé.
*   Git (optionnel si vous téléchargez le zip).

### Instructions

1.  **Cloner ou télécharger le projet** dans votre répertoire de travail.

2.  **Lancer l'application** :
    Ouvrez un terminal à la racine du projet (là où se trouve le fichier `docker-compose.yml`) et exécutez :
    ```bash
    docker-compose up --build -d
    ```
    *Cette commande va télécharger les images nécessaires, construire le backend et le frontend, et démarrer tous les services en arrière-plan.*

3.  **Vérifier le statut** :
    Vous pouvez vérifier que tout tourne correctement avec :
    ```bash
    docker-compose ps
    ```

## 🌐 Accès à l'Application

Une fois les conteneurs démarrés, vous pouvez accéder aux services aux adresses suivantes :

*   🏠 **Application Frontend** : [http://localhost](http://localhost)
*   ⚙️ **API Backend** : [http://localhost:8085/appareils](http://localhost:8085/appareils) (Exemple d'endpoint)
*   🗄️ **phpMyAdmin** : [http://localhost:8081](http://localhost:8081)
    *   *Serveur* : `mysql`
    *   *Utilisateur* : `root`
    *   *Mot de passe* : `root`

## 📸 Aperçu

### 1. Conteneurs Docker
Vue des services en cours d'exécution (backend, frontend, mysql, phpmyadmin).
<img width="638" height="107" alt="Docker Containers" src="https://github.com/user-attachments/assets/94a0819c-ed7f-47af-b148-766882f01c21" />

### 2. Base de Données (phpMyAdmin)
Interface d'administration montrant la base de données `smart-house`.
<img width="639" height="304" alt="phpMyAdmin Interface" src="https://github.com/user-attachments/assets/9c309915-566b-4063-a1b8-d588e3f43c07" />

### 3. Interface Utilisateur (Frontend)
L'application Angular permettant de visualiser et gérer les appareils.
<img width="638" height="304" alt="Frontend UI" src="https://github.com/user-attachments/assets/2a8e1de8-070a-4b01-8034-8e4342bdbbaa" />
