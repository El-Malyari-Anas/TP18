# Service de Gestion de Comptes Bancaires (gRPC + Spring Boot)

Ce projet est une implémentation d'un microservice de gestion de comptes bancaires utilisant **gRPC** pour la communication haute performance et **Spring Boot** pour l'architecture backend et la persistance des données.

## 🚀 Fonctionnalités

Le service expose une interface gRPC définie dans `CompteService.proto` avec les opérations suivantes :

1.  **AllComptes** : Récupère la liste complète des comptes bancaires.
2.  **CompteById** : Récupère les détails d'un compte spécifique via son identifiant.
3.  **TotalSolde** : Fournit des statistiques agrégées (nombre de comptes, somme totale, moyenne).
4.  **SaveCompte** : Permet de créer un nouveau compte ou de mettre à jour un compte existant.

## 🛠 Stack Technique

*   **Langage** : Java 17
*   **Framework** : Spring Boot 3.4.0
*   **Communication** : gRPC (Protobuf 3)
*   **Base de Données** : H2 (In-memory) - les données sont réinitialisées à chaque redémarrage.
*   **Build Tool** : Maven

## 📋 Prérequis

*   JDK 17 installé.
*   Maven installé (ou utilisez le wrapper `mvnw` inclus).
*   Un client gRPC pour tester (ex: [BloomRPC](https://github.com/bloomrpc/bloomrpc), [Postman](https://www.postman.com/), ou [Garp](https://github.com/fullstorydev/grpcurl)).

## ⚙️ Installation et Exécution

1.  **Cloner le projet**
    ```bash
    git clone <votre-repo-url>
    cd <dossier-du-projet>
    ```

2.  **Compiler le projet et générer les stubs gRPC**
    Windows :
    ```cmd
    mvn clean install
    ```
    *Cette étape est cruciale pour générer les classes Java à partir du fichier `.proto`.*

3.  **Lancer l'application**
    Windows :
    ```cmd
    mvn spring-boot:run
    ```

    Le serveur gRPC démarrera par défaut sur le port configuré (souvent 9090 be par défaut pour gRPC dans Spring Boot, vérifiez `application.properties` si nécessaire).

## 📂 Structure du Projet

```text
src
├── main
│   ├── proto
│   │   └── CompteService.proto      # Définitions des messages et services gRPC
│   │
│   └── java
│       └── org.example.grpc2
│           ├── controllers          # Implémentation du service gRPC (CompteServiceImpl)
│           ├── entities             # Entités JPA (Compte)
│           ├── repositories         # Interface Spring Data JPA
│           └── services             # Logique métier
```

## 📸 Aperçu de l'API

Exemples d'utilisation du service via un client gRPC.

### Création d'un compte (SaveCompte)
Permet d'ajouter un compte avec un solde initial, une date et un type (COURANT=0, EPARGNE=1).
![Exemple SaveCompte](img.png)

### Liste des comptes (AllComptes)
Retourne tous les comptes enregistrés en base.
![Exemple AllComptes](img_1.png)

### Autres Opérations
*   **CompteById** : Requiert un ID (String).
*   **TotalSolde** : Retourne un objet `SoldeStats` avec `count`, `sum`, et `average`.