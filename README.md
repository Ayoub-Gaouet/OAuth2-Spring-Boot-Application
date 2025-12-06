# 🔐 OAuth2 Spring Boot Application

Une application Spring Boot moderne démontrant l'intégration OAuth2 avec GitHub pour l'authentification sécurisée.

## 📋 Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation](#utilisation)
- [Structure du projet](#structure-du-projet)
- [Technologies utilisées](#technologies-utilisées)
- [Contribution](#contribution)
- [Auteur](#auteur)

## ✨ Fonctionnalités

- ✅ Authentification OAuth2 via GitHub
- ✅ Sécurisation des routes avec Spring Security
- ✅ API REST protégée
- ✅ Configuration centralisée
- ✅ Support de Spring Boot 3.5.4
- ✅ Java 17

## 📦 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- **Java 17** ou supérieur ([Télécharger](https://www.oracle.com/java/technologies/downloads/#java17))
- **Maven 3.6+** ([Télécharger](https://maven.apache.org/download.cgi))
- Un compte **GitHub** avec authentification OAuth2 configurée
- **Git**

## 🚀 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/ayoubgaouet/Oauth2.git
cd Oauth2
```

### 2. Compiler le projet

```bash
mvn clean install
```

### 3. Lancer l'application

```bash
mvn spring-boot:run
```

L'application démarre par défaut sur `http://localhost:8080`

## ⚙️ Configuration

### Configuration OAuth2 GitHub

1. **Créer une OAuth App sur GitHub** :
   - Accédez à [GitHub Developer Settings](https://github.com/settings/developers)
   - Cliquez sur **New OAuth App**
   - Remplissez les champs :
     - **Application name** : Votre nom d'application
     - **Homepage URL** : `http://localhost:8080`
     - **Authorization callback URL** : `http://localhost:8080/login/oauth2/code/github`

2. **Récupérer les credentials** :
   - Copiez votre `Client ID`
   - Générez et copiez votre `Client Secret`

3. **Configurer les variables d'environnement** :

   Modifiez le fichier `src/main/resources/application.properties` :

   ```properties
   spring.application.name=Oauth2
   spring.security.oauth2.client.registration.github.client-id=<VOTRE_CLIENT_ID>
   spring.security.oauth2.client.registration.github.client-secret=<VOTRE_CLIENT_SECRET>
   ```

   **⚠️ Attention** : Ne commitez jamais vos credentials directement. Utilisez plutôt des variables d'environnement :

   ```bash
   export GITHUB_CLIENT_ID=<VOTRE_CLIENT_ID>
   export GITHUB_CLIENT_SECRET=<VOTRE_CLIENT_SECRET>
   ```

   Puis modifiez `application.properties` :

   ```properties
   spring.security.oauth2.client.registration.github.client-id=${GITHUB_CLIENT_ID}
   spring.security.oauth2.client.registration.github.client-secret=${GITHUB_CLIENT_SECRET}
   ```

## 📖 Utilisation

### Accès à l'application

1. Lancez l'application : `mvn spring-boot:run`
2. Ouvrez votre navigateur et allez sur : `http://localhost:8080`
3. Vous serez redirigé vers GitHub pour l'authentification
4. Après authentification réussie, vous accédez à l'application

### API Endpoints

#### GET /api/hello

Retourne un message de bienvenue pour les utilisateurs authentifiés.

**Requête** :
```bash
curl -X GET http://localhost:8080/api/hello
```

**Réponse** :
```json
{
  "message": "Salut tu es bien authentifié !"
}
```

**⚠️ Note** : Cet endpoint requiert une authentification OAuth2 valide.

## 📁 Structure du projet

```
Oauth2/
├── src/
│   ├── main/
│   │   ├── java/com/ayoubgaouet/oauth2/
│   │   │   ├── Oauth2Application.java          # Point d'entrée de l'application
│   │   │   ├── SecurityConfig.java             # Configuration de sécurité OAuth2
│   │   │   └── oAuth2Controller.java           # Contrôleur REST
│   │   └── resources/
│   │       ├── application.properties          # Configuration de l'application
│   │       ├── static/                         # Fichiers statiques
│   │       └── templates/                      # Templates HTML
│   └── test/
│       └── java/.../Oauth2ApplicationTests.java
├── pom.xml                                      # Configuration Maven
├── README.md                                    # Ce fichier
└── HELP.md                                      # Aide supplémentaire
```

## 🛠️ Technologies utilisées

| Technologie | Version | Rôle |
|------------|---------|------|
| Spring Boot | 3.5.4 | Framework principal |
| Spring Security | 6.x | Sécurité et OAuth2 |
| Spring OAuth2 Client | 6.x | Client OAuth2 |
| Maven | 3.6+ | Gestion de dépendances |
| Java | 17+ | Langage de programmation |
| GitHub OAuth2 | - | Fournisseur d'authentification |

## 🔍 Configuration détaillée

### SecurityConfig.java

Cette classe configure la sécurité de l'application :

- ✅ Toutes les requêtes requièrent une authentification
- ✅ Login OAuth2 GitHub activé
- ✅ Utilise les paramètres par défaut de Spring Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests((requests) -> requests
                .anyRequest().authenticated())
            .oauth2Login(Customizer.withDefaults());
        return http.build();
    }
}
```

## 🔒 Sécurité

- Les credentials OAuth2 doivent être stockés en variables d'environnement
- Ne jamais commiter vos secrets dans Git
- Utilisez un fichier `.env` avec gitignore configuré

Exemple `.gitignore` :
```
.env
application-local.properties
```

## 🧪 Tests

Lancer les tests unitaires :

```bash
mvn test
```

## 🐛 Dépannage

### Erreur : "Unauthorized (401)"

Vérifiez que :
- Votre `Client ID` et `Client Secret` sont corrects
- L'URL de callback correspond à celle dans GitHub
- Votre session OAuth2 n'a pas expiré

### Erreur : "CORS"

Modifiez `SecurityConfig.java` pour ajouter la configuration CORS si nécessaire.

### Erreur : "Port 8080 déjà utilisé"

```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"
```

## 📚 Ressources utiles

- [Spring Security OAuth2 Documentation](https://spring.io/projects/spring-security)
- [GitHub OAuth2 Setup](https://docs.github.com/en/developers/apps/building-oauth-apps)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)

## 🤝 Contribution

Les contributions sont les bienvenues ! Veuillez :

1. Fork le projet
2. Créer une branche pour votre feature (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👤 Auteur

**Ayoub Gaouet**

- GitHub: [@ayoubgaouet](https://github.com/Ayoub-Gaouet)

---

<div align="center">

**[⬆ Retour en haut](#-oauth2-spring-boot-application)**

</div>

