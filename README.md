# 🌐 IoT-Grid: High-Performance Polyglot Telemetry Pipeline

IoT-Grid es una plataforma de monitoreo de activos en tiempo real diseñada bajo una arquitectura de microservicios políglota. El sistema está orquestado con .NET Aspire y demuestra cómo integrar diferentes stacks tecnológicos para resolver retos específicos de escalabilidad, resiliencia y eficiencia de recursos.

## 🏗️ System Architecture

El proyecto implementa un flujo de datos desacoplado para garantizar que la ingesta de telemetría nunca se vea interrumpida por la carga de procesamiento o la persistencia en base de datos.

## 🧩 Component Stack

- **Ingestor (Go)**: Servicio de alta concurrencia encargado de recibir ráfagas de datos IoT vía HTTP/UDP y almacenarlos en un buffer de Redis.
- **Core Processor (.NET 9)**: Worker service que consume, valida (FluentValidation) y persiste los datos en PostgreSQL.
- **Public API (Bun + TypeScript)**: Gateway ligero y de baja latencia para que terceros consulten datos históricos y estado de sensores.
- **Admin Dashboard (Blazor + SignalR)**: Interfaz web reactiva para visualización en tiempo real y gestión de dispositivos.
- **Orchestrator (.NET Aspire)**: Gestión de ciclo de vida, descubrimiento de servicios y observabilidad.

## 🚀 Key Features

### 📡 High-Inbound Ingestion (Go)
- **Non-blocking I/O**: Capacidad para manejar miles de eventos por segundo con una huella de memoria mínima (<20MB).
- **Fail-safe Buffering**: Uso de Redis como Message Broker para nivelar la carga (Load Leveling) y evitar la pérdida de datos ante caídas del backend.

### 🧠 Robust Data Processing (.NET)
- **Resilient Workers**: Procesamiento por lotes (Batching) para optimizar las escrituras en base de datos.
- **Domain Integrity**: Lógica de negocio centralizada con tipado fuerte y validaciones complejas.
- **Real-time Push**: Integración nativa con SignalR para notificar anomalías al dashboard en <200ms.

### ⚡ Lightning-Fast Public API (Bun/TS)
- **Minimal Footprint**: API pública construida sobre Hono/Elysia para un consumo de RAM ultra reducido.
- **Schema Safety**: Validación de entrada y salida mediante Zod, garantizando contratos consistentes para desarrolladores externos.
- **Auto-Documentation**: Generación automática de especificación OpenAPI (Swagger).

### 📊 Observability & DevEx (.NET Aspire)
- **Distributed Tracing**: Seguimiento completo de una petición desde el Ingestor (Go) hasta la DB (.NET) visible en el Dashboard de Aspire.
- **Centralized Logging**: Logs unificados de todos los microservicios para facilitar el debugging.

## 🛠️ Tech Stack & Requirements

| Layer          | Technology          | Why?                                      |
|----------------|---------------------|-------------------------------------------|
| Orchestration  | .NET Aspire        | Cloud-native development & observability. |
| Ingestion      | Go                  | Native concurrency & low-level network performance. |
| Core & UI      | C# (Blazor)        | Type safety, SignalR, and Enterprise-grade tools. |
| Public API     | Bun + TS           | Best-in-class JS runtime & developer experience. |
| Storage        | PostgreSQL         | Relational integrity for historical sensor data. |
| Cache          | Redis              | High-speed data buffering. |

## 📋 Roadmap & Features to Explore

- [ ] Auth Layer: Implementación de Keycloak o Auth0 para asegurar la API Pública.
- [ ] Anomaly Detection: Integración de un microservicio de ML o reglas simples para detectar fallos en sensores.
- [ ] Multi-protocol: Soporte para MQTT además de HTTP.
- [ ] Containerization: Despliegue listo para Kubernetes (K8s) vía Aspire manifest.

## 💻 Getting Started

1. Clonar el repositorio.
2. Asegurarse de tener instalado: .NET 9 SDK, Docker Desktop, Go 1.2x, y Bun.
3. Ejecutar el proyecto de orquestación:

   ```bash
   dotnet run --project IoTGrid.AppHost
   ```

4. Abrir el Dashboard de Aspire para monitorear los servicios.