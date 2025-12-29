# TP20 - Microservices Complet (Eureka + Gateway + Feign)

<div align="center">

## 🏗️ Architecture Microservices Production-Ready

[![Eureka](https://img.shields.io/badge/Discovery-Eureka-blue)](https://spring.io/projects/spring-cloud-netflix)
[![Gateway](https://img.shields.io/badge/Gateway-Spring%20Cloud-brightgreen)](https://spring.io/projects/spring-cloud-gateway)
[![OpenFeign](https://img.shields.io/badge/Communication-OpenFeign-orange)](https://spring.io/projects/spring-cloud-openfeign)

</div>

---

## 🎯 Évolution depuis TP19

| Aspect | TP19 | TP20 |
|--------|------|------|
| Gateway | Basique | Routes dynamiques |
| Load Balancing | Simple | Round Robin |
| Resilience | Aucun | Circuit Breaker |
| Monitoring | Non | Actuator |

## 🌐 Architecture

```
          Clients
              │
              ▼
    ┌─────────────────┐
    │     GATEWAY     │ :8888
    │  Load Balancer  │
    └────────┬────────┘
             │
    ┌────────┴────────┐
    │                 │
    ▼                 ▼
┌───────┐       ┌───────┐
│Client │ ◄───► │Voiture│
│Service│ Feign │Service│
│ :8088 │       │ :8089 │
└───────┘       └───────┘
    │               │
    └───────┬───────┘
            ▼
    ┌─────────────────┐
    │     EUREKA      │ :8761
    │  Service Disco  │
    └─────────────────┘
```

## 🔧 Configuration Gateway

```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true          # Auto-discovery Eureka
          lower-case-service-id: true
      routes:
        - id: client-service
          uri: lb://SERVICE-CLIENT
          predicates:
            - Path=/clients/**
```

## 📡 Endpoints

| Via Gateway | Résultat |
|-------------|----------|
| `GET /clients` | Liste clients |
| `GET /clients/{id}` | Client + ses voitures |
| `GET /voitures` | Toutes les voitures |
| `GET /voitures/{id}` | Voiture + propriétaire |

## 🚀 Démarrage Complet

```bash
# Script de démarrage
./start-all.sh

# Ou manuellement dans l'ordre:
# 1. eureka-server → 2. services → 3. gateway
```

## 📸 Démonstrations

![Services enregistrés](img.png)
![Gateway routing](img_1.png)
![Load balancing](img_2.png)
![Communication](img_3.png)

---
*TP20 - Microservices en production*
