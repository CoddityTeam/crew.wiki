## Mise en place et montée en charge d’une plateforme d’activation de services

- **Secteur :** Télécoms
- **Intervention :** Backend

### Programme
Notre client a acquis les droits de diffusion de certains programmes. Afin de les proposer aux clients d’autres opérateurs, il a mis en place une plateforme d’activation de services Over The Top.

Nos deux développeurs backend ont rejoint l’équipe de R&D interne afin de créer l’infrastructure dédiée à cette plateforme OTT.

### Challenge
- Plateforme traitant un CA mensuel de plusieurs millions d’euros avec de fortes disparités de charge
- Infrastructure indépendante du SI

### Réalisations
- Système asynchrone de prise de commande jusqu’à 100 req/s
- Mise en place de la CI/CD avec Gitlab
- Panier dynamique unique pour tous les clients fronts
- Benchmark de charge automatisé 

### Focus Technique
- PHP7, Node.js, RabbitMQ, Stack ELK, Cassandra, GIT, Ansible, Docker

### Equipe Coddity
- 2 développeurs backend
- Durée : 2 ans

### Dispositif
- **Equipe cliente**: 3 développeurs
- **Méthodologie**: DevOps, Agile, amélioration continue
- **Qualité du code**: TDD, Couverture de code importante, tests d'intégration