# Roadbook API

API REST de carnets de voyage. Projet d'apprentissage, public, destiné à
servir de démonstration en entretien : le code doit être lisible et justifiable.

## Stack
- Java 17+, Spring Boot 4.2.0, Maven (wrapper : ./mvnw)
- PostgreSQL, [Flyway pour les migrations]
- Tests : JUnit 5, Mockito, [Testcontainers]
- IA : Spring AI 2.1.x avec Ollama en local (profil par défaut), profil `cloud` pour Anthropic

## Commandes
- Build et tests : ./mvnw clean verify
- Lancer l'application : ./mvnw spring-boot:run
- Un seul test : ./mvnw -Dtest=NomDuTest test

## Architecture
- Package racine : dev.roadbook
- Organisation par fonctionnalité (voyage, etape, ...), pas par couche technique
- Contrôleur -> service -> repository ; les contrôleurs ne contiennent aucune logique métier
- DTO en records Java ; les entités JPA ne sortent jamais du service

## Conventions
- Erreurs HTTP au format ProblemDetail
- Validation avec Jakarta Validation sur les DTO
- Pas de @Autowired sur les champs : injection par constructeur
- Nommage du domaine en français (Voyage, Etape), code technique en anglais
- Un test d'intégration au minimum par endpoint

## Règles strictes
- Ne jamais modifier une migration déjà appliquée : en créer une nouvelle
- Aucun secret dans le dépôt : clés API via variables d'environnement
- Ne pas ajouter de dépendance sans le signaler
- Ne pas désactiver ou supprimer un test pour faire passer la CI
- Une branche et une PR par ticket

## Définition de « terminé »
Critères d'acceptation du ticket remplis, ./mvnw clean verify vert, CI verte.