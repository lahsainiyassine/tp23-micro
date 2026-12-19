# TP 23 : Migration de Eureka vers Consul

Architecture migrée depuis Eureka vers Consul (`http://localhost:8500`) :
- `Client` (`SERVICE-CLIENT`, port `8088`, MySQL `Micro_ClientDB`)
- `Voiture` (`SERVICE-VOITURE`, port `8089`, MySQL `Micro_VoitureDB`)
- `Gateway` (`SERVICE-GATEWAY`, port `8888`)

## Démarrage
1. Lancer Consul : `docker compose up -d` (ou `consul agent -dev`) → UI sur `http://localhost:8500/`
2. Démarrer `Client`, `Voiture`, `Gateway` via `./mvnw spring-boot:run`
3. Vérifier l'enregistrement des 3 services dans Consul UI (`passing`).

## Capture d'écran d'exécution

Commande exécutée : `.\mvnw.cmd test (Client, Gateway, Voiture)`

![Capture d'exécution - tp23-micro](screenshots/execution.png)
