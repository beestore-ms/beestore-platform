# BeeStore — Plateforme microservices

Projet fil rouge de la formation DevSecOps & Microservices.
Ce dépôt regroupe l'infrastructure commune et référence les trois applications sous forme de sous-modules Git.

| Dossier | Dépôt | Rôle | Port |
|---|---|---|---|
| `product-service` | [beestore-ms/product-service](https://github.com/beestore-ms/product-service) | Catalogue produits, consomme les événements de commande | 8081 |
| `order-service` | [beestore-ms/order-service](https://github.com/beestore-ms/order-service) | Commandes, publie `OrderCreated` dans Kafka | 8082 |
| `frontend` | [beestore-ms/beestore-frontend](https://github.com/beestore-ms/beestore-frontend) | Interface Angular | 4200 |

Contenu propre à ce dépôt :

- `docker-compose.yml` : Kafka (KRaft), une base MySQL par service, Kafka UI et phpMyAdmin (profil `dev`)
- `pom.xml` : POM agrégateur, permet d'ouvrir et de compiler les deux services ensemble dans IntelliJ
- `.env.example` : modèle des variables d'environnement (le fichier `.env` n'est jamais versionné)

## Architecture

```
            Angular (4200)
             /         \
   /api/products     /api/orders
           |             |
   product-service   order-service
       (8081)           (8082)
           |             |
     product-db      order-db
       (3307)          (3308)
           ^             |
           |   Kafka     v
           +--- topic order-events ---+
```

order-service enregistre la commande puis publie un événement dans le topic `order-events` (3 partitions, clé = id de la commande).
product-service le consomme (groupe `product-service`) et vérifie le stock.

## Prérequis

- Java 17, Maven 3.9+
- Node.js 20+ et npm
- Docker Desktop
- Git

## Récupérer le projet

```bash
git clone --recurse-submodules https://github.com/beestore-ms/beestore-platform.git
cd beestore-platform
```

Si le dépôt a été cloné sans `--recurse-submodules` (dossiers des services vides) :

```bash
git submodule update --init --recursive
```

## Démarrer l'environnement

1. Variables d'environnement (facultatif : sans `.env`, les valeurs par défaut de développement s'appliquent)

   ```bash
   cp .env.example .env          # PowerShell : Copy-Item .env.example .env
   ```

2. Infrastructure

   ```bash
   docker compose --profile dev up -d
   docker compose ps
   ```

   Sans `--profile dev`, seuls Kafka et les deux bases démarrent.

3. Microservices (à la racine)

   ```bash
   mvn clean install -DskipTests
   ```

   Puis lancer `ProductServiceApplication` et `OrderServiceApplication` depuis IntelliJ.

4. Front

   ```bash
   cd frontend
   npm install
   npm start
   ```

## URLs utiles

| Outil | URL |
|---|---|
| Application | http://localhost:4200 |
| Swagger product-service | http://localhost:8081/swagger-ui.html |
| Swagger order-service | http://localhost:8082/swagger-ui.html |
| Kafka UI | http://localhost:8090 |
| phpMyAdmin | http://localhost:8083 (serveurs `product-db` et `order-db`) |

Tous les ports sont liés à `127.0.0.1` : ils ne sont accessibles que depuis le poste de travail.

## Arrêter

```bash
docker compose --profile dev down        # conserve les données
docker compose --profile dev down -v     # supprime aussi les volumes (bases vides)
```

Après un `down -v`, relancer les deux services Spring Boot : les tables sont recréées au démarrage.

## Travailler avec les sous-modules

Chaque service est un dépôt indépendant. On travaille et on commit **dans le dossier du service** :

```bash
cd product-service
git switch -c feature/ma-fonctionnalite
# ... modifications ...
git add .
git commit -m "Description du changement"
git push -u origin feature/ma-fonctionnalite
```

Puis on ouvre une pull request sur le dépôt du service. La branche `main` n'accepte pas de push direct.

Le dépôt parent pointe vers un commit précis de chaque service. Pour le faire avancer après une fusion :

```bash
cd product-service && git switch main && git pull && cd ..
git add product-service
git commit -m "Mise à jour de product-service"
git push
```

Pour récupérer les dernières versions de tous les services :

```bash
git pull
git submodule update --remote --merge
```

## Sécurité

- Ne jamais commiter de fichier `.env`, de mot de passe ou de clé : seul `.env.example` est versionné.
- Les mots de passe par défaut (`root`) sont réservés au développement local.
- Vérifier `git status` avant chaque commit.
