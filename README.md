# 🚀 Application Quarkus 3-Tiers - Guide d'Installation Docker

## 📋 Description

Application complète composée de :
- **Frontend** : Interface utilisateur Quarkus (JSF/PrimeFaces)
- **Backend** : API REST Quarkus avec JPA/Hibernate
- **Base de données** : MySQL 8.0

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   Quarkus       │    │   API REST      │    │   MySQL 8.0     │
│   Port: 8080    │───▶│   Port: 8081    │───▶│   Port: 3306    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## ⚡ Démarrage rapide

### 1. Prérequis
- Docker Desktop installé
- Docker Compose installé
- Git (optionnel)

### 2. Démarrage de l'application
```bash
# Cloner ou télécharger le projet
# cd dans le dossier contenant docker-compose.yml

# Démarrer tous les services
docker-compose up -d

# Vérifier que tous les conteneurs fonctionnent
docker-compose ps
```

### 3. Accès à l'application
- **Frontend** : http://localhost:8080
- **API REST** : http://localhost:8081
- **Swagger UI** : http://localhost:8081/q/swagger-ui
- **OpenAPI** : http://localhost:8081/q/openapi

## 📁 Structure des fichiers

```
projet-docker/
├── docker-compose.yml          # Configuration Docker Compose
├── README.md                   # Ce fichier
├── frontend/
│   └── frontend-runner.jar     # JAR du frontend Quarkus
├── backend/
│   └── backend-runner.jar      # JAR du backend API REST
└── mysql/
    ├── init.sql               # Script d'initialisation de la base
    └── data/                  # Données persistantes MySQL
```

## ⚙️ Configuration détaillée

### Variables d'environnement

Le fichier `.env` (optionnel) peut contenir :
```env
# Ports
FRONTEND_PORT=8080
BACKEND_PORT=8081
MYSQL_PORT=3306

# Base de données
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE=serveur_quarkus_java
MYSQL_USER=quarkus
MYSQL_PASSWORD=quarkus

# Versions
MYSQL_VERSION=8.0
JAVA_VERSION=21
```

### Ports utilisés
| Service  | Port interne | Port externe | Description                    |
|----------|--------------|--------------|--------------------------------|
| Frontend | 8080         | 8080         | Interface utilisateur          |
| Backend  | 8081         | 8081         | API REST                       |
| MySQL    | 3306         | 3306         | Base de données                |

## 🛠️ Commandes utiles

### Gestion des conteneurs
```bash
# Démarrer tous les services
docker-compose up -d

# Arrêter tous les services
docker-compose down

# Voir les logs
docker-compose logs -f

# Voir les logs d'un service spécifique
docker-compose logs -f backend

# Redémarrer un service
docker-compose restart backend

# Reconstruire et redémarrer
docker-compose up -d --build
```

### Gestion de la base de données
```bash
# Se connecter à MySQL
docker-compose exec mysql mysql -u quarkus -p serveur_quarkus_java

# Backup de la base
docker-compose exec mysql mysqldump -u quarkus -p serveur_quarkus_java > backup.sql

# Restore de la base
docker-compose exec -T mysql mysql -u quarkus -p serveur_quarkus_java < backup.sql

# Voir les tables
docker-compose exec mysql mysql -u quarkus -p -e "USE serveur_quarkus_java; SHOW TABLES;"
```

### Mise à jour de l'application
```bash
# 1. Arrêter l'application
docker-compose down

# 2. Remplacer les JARs dans les dossiers frontend/ et backend/

# 3. Redémarrer
docker-compose up -d --build
```

## 🐛 Résolution des problèmes

### Les conteneurs ne démarrent pas
```bash
# Vérifier les logs
docker-compose logs

# Vérifier l'état des conteneurs
docker-compose ps

# Vérifier les ports disponibles
netstat -an | findstr "8080\|8081\|3306"  # Windows
netstat -tlnp | grep -E "8080|8081|3306"   # Linux/Mac
```

### Problèmes de connexion à la base de données
```bash
# Vérifier que MySQL est prêt
docker-compose exec mysql mysql -u root -p -e "SELECT 1;"

# Redémarrer MySQL
docker-compose restart mysql

# Voir les logs MySQL
docker-compose logs mysql
```

### Problèmes de communication entre services
```bash
# Tester la connectivité réseau
docker-compose exec frontend ping backend
docker-compose exec backend ping mysql

# Vérifier les variables d'environnement
docker-compose exec backend printenv | grep -i mysql
```

### Réinitialisation complète
```bash
# ATTENTION: Supprime toutes les données !
docker-compose down -v
docker-compose up -d --build
```

## 📊 Monitoring et maintenance

### Vérification de santé
```bash
# Status des services
curl http://localhost:8080/health  # Frontend
curl http://localhost:8081/health  # Backend

# Métriques (si activées)
curl http://localhost:8081/q/metrics
```

### Nettoyage
```bash
# Supprimer les conteneurs arrêtés
docker container prune

# Supprimer les images non utilisées
docker image prune

# Nettoyage complet (ATTENTION!)
docker system prune -a
```

## 🔒 Sécurité en production

⚠️ **Important** : Ce setup est conçu pour le développement

Pour la production, modifiez :
- Changez tous les mots de passe par défaut
- Utilisez des secrets Docker
- Activez HTTPS
- Configurez un reverse proxy (nginx, traefik)
- Limitez l'exposition des ports

## 📞 Support

### Logs utiles
```bash
# Logs de tous les services
docker-compose logs --tail=100

# Logs en temps réel
docker-compose logs -f
```

### Informations système
```bash
# Version Docker
docker --version
docker-compose --version

# Espace disque utilisé
docker system df
```

## 🚀 Développement

### Modifications en cours de développement
Pour les modifications fréquentes, montez les sources en volumes :
```yaml
# Dans docker-compose.yml
volumes:
  - ./src:/app/src
```

### Variables d'environnement de développement
```bash
# Mode debug pour le backend
QUARKUS_LOG_LEVEL=DEBUG
QUARKUS_HIBERNATE_ORM_LOG_SQL=true
```

---

## 📝 Notes

- Les données MySQL sont persistées dans le volume `mysql_data`
- Les logs sont disponibles via `docker-compose logs`
- L'application démarre automatiquement au boot du système si configuré

Pour plus d'informations, consultez la documentation Quarkus : https://quarkus.io/
