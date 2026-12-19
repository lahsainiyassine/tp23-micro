# TP 23 : Migration de Eureka vers Consul

Architecture migrée depuis Eureka vers Consul (`http://localhost:8500`) :
- `Client` (`SERVICE-CLIENT`, port `8088`, MySQL `Micro_ClientDB`)
- `Voiture` (`SERVICE-VOITURE`, port `8089`, MySQL `Micro_VoitureDB`)
- `Gateway` (`SERVICE-GATEWAY`, port `8888`)

## Démarrage
1. Lancer Consul : `docker compose up -d` (ou `consul agent -dev`) → UI sur `http://localhost:8500/`
2. Démarrer `Client`, `Voiture`, `Gateway` via `./mvnw spring-boot:run`
3. Vérifier l'enregistrement des 3 services dans Consul UI (`passing`).


## Captures d'écran d'exécution

### 1. Configuration Consul Discovery & API Gateway
![Configuration Consul Discovery & API Gateway](screenshots/01-architecture-consul-gateway.png)

### 2. Validation des services Docker Compose (`docker compose config --services`)
![Validation des services Docker Compose (`docker compose config --services`)](screenshots/02-validation-docker-compose.png)

### 3. Tests unitaires et d'intégration des services
![Tests unitaires et d'intégration des services](screenshots/03-tests-services.png)
