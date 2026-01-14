# Key Architectural Decisions
To ensure the Regimo ecosystem is both secure and developer-friendly, the following architectural choices have been implemented:

- **Hot-Reloading via Volume Mapping:** The ./schema/ontology directory is mapped directly into the socket-rdmo container. This ensures that any updates pulled into your submodule are immediately available to the microservices at runtime without requiring a container rebuild.

- **Infrastructure Isolation:** The Kafka and Zookeeper configurations are decoupled from the application logic, adhering to the standards defined in the regimo-infrastructure requirements for the KIT lab environment.

- **Credential Security:** By utilising ${RDMO_API_TOKEN} within the configuration, we ensure that sensitive KIT research credentials remain in a local .env file, preventing accidental exposure in the public GitHub history.

## How to Run
Follow these steps to launch the Energy Data Orchestrator in your local environment:

### 1. Synchronise Components
Ensure all micro-services and the ontology submodule are updated to their latest versions:

```bash
git submodule update --remote --merge
```

### 2. Configure Environment Variables
Create a local environment file by copying the provided template. This is where you will input your RDMO and Kafka credentials.

```bash
cp .env.example .env
```

Open `.env` in your editor and provide the necessary API tokens.

### 3. Launch the Ecosystem
Use Docker Compose to build the images and start the Kafka bus alongside the functional sockets:

```bash
docker-compose up --build
```

