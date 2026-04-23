# 🚀 Guide de Démarrage Rapide - Rent Service

## 📦 Installation & Configuration

### Prérequis
- Java 21 (JDK Adoptium ou OpenJDK)
- Gradle 8.4 (fourni avec `gradlew`)
- Git (pour clone le projet)

### Étapes d'Installation

```bash
# 1. Cloner le projet
git clone <repository-url>
cd rent/MyService

# 2. Vérifier Java
java -version  # Doit afficher Java 21

# 3. Build du projet
./gradlew clean build
```

---

## ✅ Exécution des Tests

### Tests Unitaires & Web
```bash
./gradlew test
```

### Avec rapport de couverture
```bash
./gradlew test jacocoTestReport
```

### Tests spécifiques
```bash
# Tests de l'entité Car
./gradlew test --tests "*CarTest*"

# Tests du service
./gradlew test --tests "*CarServiceTest*"

# Tests web/REST
./gradlew test --tests "*RentServiceRestTest*"
```

---

## 🏃 Lancer l'Application

### En mode développement
```bash
./gradlew bootRun
```

L'application sera disponible à : `http://localhost:8080`

### Tester les endpoints

**Endpoint racine :**
```bash
curl http://localhost:8080/
# Réponse: Hello
```

**Ajouter une voiture :**
```bash
curl -X POST http://localhost:8080/cars \
  -H "Content-Type: application/json" \
  -d '{"plateNumber":"ABC123","brand":"Toyota","price":15000.0}'
```

**Lister toutes les voitures :**
```bash
curl http://localhost:8080/cars
```

**Récupérer une voiture :**
```bash
curl http://localhost:8080/cars/ABC123
```

---

## 📊 Consulter les Rapports

### Couverture de Code (JaCoCo)
Après exécution des tests :
```bash
# Ouvrir le rapport HTML
open MyService/build/reports/jacoco/test/index.html
# Ou sous Windows
start MyService/build/reports/jacoco/test/index.html
```

### Rapports de Test
```bash
# Ouverture du rapport
open MyService/build/reports/tests/test/index.html
# Ou sous Windows
start MyService/build/reports/tests/test/index.html
```

---

## 🐳 Build Docker

### Créer l'image
```bash
docker build -t myservice:latest .
```

### Lancer le conteneur
```bash
docker run -p 8080:8080 myservice:latest
```

---

## 📝 Structure du Projet

```
rent/
├── MyService/
│   ├── src/main/java/com/example/myservice/
│   │   ├── MyServiceApplication.java
│   │   ├── entities/Car.java
│   │   ├── services/CarService.java
│   │   └── controllers/RentServiceRest.java
│   │
│   ├── src/test/java/com/example/myservice/
│   │   ├── entities/CarTest.java
│   │   ├── services/CarServiceTest.java
│   │   └── controllers/RentServiceRestTest.java
│   │
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradlew
│   ├── Dockerfile
│   └── application.properties
│
├── .github/workflows/action.yml
├── README.md
└── PROJECT_COMPLETION_SUMMARY.md
```

---

## 🛠️ Commandes Utiles

| Commande | Description |
|----------|-------------|
| `./gradlew clean` | Nettoie le répertoire build |
| `./gradlew build` | Compile et teste le projet |
| `./gradlew bootRun` | Lance l'application |
| `./gradlew test` | Exécute les tests |
| `./gradlew jacocoTestReport` | Génère le rapport JaCoCo |
| `./gradlew sonar` | Analyse SonarQube |
| `./gradlew --refresh-dependencies` | Met à jour les dépendances |
| `./gradlew build -x test` | Build sans les tests |

---

## 🔍 Vérifier les Tests

### Résultat attendu
```
17 tests completed, 0 failed

BUILD SUCCESSFUL in Xs
```

### Si un test échoue
1. Vérifier les logs dans `build/test-results/`
2. Relancer avec `./gradlew test --stacktrace`
3. Vérifier la couverture JaCoCo

---

## 📦 Dépendances du Projet

```gradle
// Spring Boot Web
implementation 'org.springframework.boot:spring-boot-starter-web'

// Tests
testImplementation 'org.springframework.boot:spring-boot-starter-test'
testImplementation 'org.hamcrest:hamcrest:2.2'

// Coverage
jacoco '0.8.10'
```

---

## 🚀 CI/CD avec GitHub Actions

Le projet inclut un workflow GitHub Actions qui :

1. ✅ Se déclenche à chaque push sur `main`/`develop`
2. ✅ Exécute tous les tests
3. ✅ Génère un rapport JaCoCo
4. ✅ Envoie à Codecov
5. ✅ Analyse avec SonarQube
6. ✅ Build l'image Docker

Pour fonctionner, vous devez configurer le secret :
- `SONAR_TOKEN` (pour SonarQube)

---

## 🆘 Dépannage

### Erreur : "Java 21 est requis"
```bash
java -version
# Installer Java 21 si nécessaire
```

### Erreur de build Gradle
```bash
./gradlew clean --refresh-dependencies
./gradlew build
```

### Tests échouent
```bash
./gradlew test --stacktrace
# Vérifier les détails dans build/reports/tests/test/index.html
```

### Port 8080 déjà utilisé
```bash
# Changer le port dans application.properties
server.port=8081
```

---

## 📞 Support & Documentation

- **Gradle** : https://docs.gradle.org/
- **Spring Boot** : https://spring.io/projects/spring-boot
- **JUnit 5** : https://junit.org/junit5/
- **JaCoCo** : https://www.eclemma.org/jacoco/

---

**Version** : 1.0  
**Date** : Avril 2026  
**Status** : ✅ Production Ready

