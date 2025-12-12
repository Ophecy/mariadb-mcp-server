# Changelog

Toutes les modifications notables de ce projet seront documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.0.0/),
et ce projet adhère au [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-12-12

### Ajouté
- Serveur MCP initial pour MariaDB/MySQL
- 4 outils MCP : `list_databases`, `list_tables`, `describe_table`, `query_database`
- Protection automatique contre les requêtes destructives
- Format de sortie optimisé pour réduire la consommation de tokens (75-95%)
- Support des formats lisibles avec séparateurs `\n` et ` | `
- Configuration via variables d'environnement
- Pool de connexions pour meilleures performances
- Documentation complète avec exemples
- Fichier `.env.example` pour configuration rapide

### Sécurité
- Blocage automatique des requêtes DROP, DELETE, TRUNCATE, ALTER, CREATE, INSERT, UPDATE
- Seules les requêtes en lecture (SELECT, SHOW, DESCRIBE) sont autorisées
