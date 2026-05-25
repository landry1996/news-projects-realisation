# Cahier des Charges - NEXCharge AI

## Plateforme Intelligente de Gestion de Bornes de Recharge Electrique

**Version:** 1.0  
**Date:** 21 mai 2026  
**Client:** NEX Tower & NEXTERACOM  
**Statut:** Production-Ready  

---

## 1. Contexte et Problematique

### 1.1 Contexte

NEX Tower et NEXTERACOM disposent de bornes de recharge pour vehicules electriques (EV) destinees aux collaborateurs. Actuellement, la gestion de ces bornes repose sur des processus manuels, informels et non traces, generant des conflits d'usage, une absence de visibilite et aucun suivi energetique.

### 1.2 Problematique identifiee

| Probleme | Impact |
|----------|--------|
| Gestion manuelle des recharges | Perte de temps, dependance au personnel de securite |
| Opacite de la disponibilite | Deplacements inutiles, frustration des utilisateurs |
| Absence d'equite d'acces | Monopolisation par certains utilisateurs |
| Pas de systeme de reservation | Conflits et desorganisation |
| Aucun suivi de consommation | Impossibilite de facturer ou reporter |
| Pas de reporting energetique | Non-conformite aux objectifs ESG/RSE |

### 1.3 Enjeux strategiques

- **Operationnels** : Fluidifier l'acces aux bornes, reduire les conflits
- **Energetiques** : Optimiser la consommation, lisser les pics de charge
- **ESG/Durabilite** : Produire des indicateurs environnementaux mesurables
- **Experience collaborateur** : Offrir un service digital moderne et equitable

---

## 2. Vision du Produit

### 2.1 Mission

Construire une plateforme web intelligente, production-ready, qui delivre une gestion **controlee, transparente et equitable** de la recharge EV, avec visibilite temps reel, capture automatique des donnees OCPP, notifications intelligentes et une couche IA responsable.

### 2.2 Proposition de valeur

> NEXCharge AI transforme une infrastructure de recharge passive en un service intelligent, equitable et mesurable pour l'entreprise et ses collaborateurs.

### 2.3 Nom du projet

**NEXCharge AI** - Reference directe a NEX Tower / NEXTERACOM avec positionnement technologique IA.

---

## 3. Perimetre Fonctionnel

### 3.1 Modules fonctionnels

```
+-------------------------------------------------------------------+
|                        NEXCharge AI                                |
+-------------------------------------------------------------------+
|                                                                   |
|  +----------------+  +-------------------+  +------------------+  |
|  | Authentification|  | Gestion Bornes    |  | Reservation      |  |
|  | SSO / RBAC     |  | Temps Reel        |  | Intelligente     |  |
|  +----------------+  +-------------------+  +------------------+  |
|                                                                   |
|  +----------------+  +-------------------+  +------------------+  |
|  | OCPP Capture   |  | Notifications     |  | Reporting &      |  |
|  | Consommation   |  | Intelligentes     |  | Sustainability   |  |
|  +----------------+  +-------------------+  +------------------+  |
|                                                                   |
|  +----------------+  +-------------------+                        |
|  | Couche IA      |  | Administration    |                        |
|  | Responsable    |  | & Configuration   |                        |
|  +----------------+  +-------------------+                        |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### 3.2 Module 1 : Authentification & Autorisation

#### 3.2.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| AUTH-01 | Authentification par SSO (SAML 2.0 / OpenID Connect) | P0 |
| AUTH-02 | Integration avec le fournisseur d'identite d'entreprise (Azure AD / Okta / Keycloak) | P0 |
| AUTH-03 | Gestion des roles : USER, ADMIN, FACILITY_MANAGER | P0 |
| AUTH-04 | Single Sign-Out | P1 |
| AUTH-05 | Session management avec tokens JWT (access + refresh) | P0 |
| AUTH-06 | Protection CSRF, rate limiting sur les endpoints | P0 |

#### 3.2.2 Roles et permissions

| Role | Permissions |
|------|------------|
| USER | Voir bornes, reserver, consulter ses sessions, recevoir notifications |
| ADMIN | Tout USER + gerer bornes, voir tous les rapports, configurer le systeme |
| FACILITY_MANAGER | Tout ADMIN + gerer utilisateurs, exporter donnees, configurer IA |

#### 3.2.3 Flux SSO

```
Utilisateur -> Frontend -> Redirect IdP (Azure AD/Okta)
    -> Authentification IdP
    -> Callback avec Authorization Code
    -> Backend echange code contre tokens
    -> Creation session applicative (JWT)
    -> Redirect vers dashboard
```

---

### 3.3 Module 2 : Gestion des Bornes & Disponibilite Temps Reel

#### 3.3.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| BORNE-01 | Afficher la liste de toutes les bornes avec leur statut | P0 |
| BORNE-02 | Vue cartographique des bornes (plan du parking) | P1 |
| BORNE-03 | Mise a jour du statut en temps reel via WebSocket | P0 |
| BORNE-04 | Historique des changements de statut | P1 |
| BORNE-05 | Filtrage par localisation (NEX Tower / NEXTERACOM), type de connecteur, puissance | P1 |
| BORNE-06 | Indicateur visuel clair : disponible / occupee / reservee / maintenance / hors ligne | P0 |

#### 3.3.2 Etats d'une borne

```
                    +-------------+
          +-------->| AVAILABLE   |<--------+
          |         +-------------+         |
          |              |                  |
          |              v                  |
     +----------+   +-------------+    +----------+
     | OFFLINE  |   | RESERVED    |    |MAINTENANCE|
     +----------+   +-------------+    +----------+
          ^              |                  ^
          |              v                  |
          |         +-------------+         |
          +---------|  CHARGING   |---------+
                    +-------------+
```

#### 3.3.3 Donnees d'une borne

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID | Identifiant unique |
| name | String | Nom affiche (ex: "Borne A1") |
| location | Enum | NEX_TOWER, NEXTERACOM |
| floor | String | Etage/zone (ex: "P1", "P2") |
| connectorType | Enum | TYPE_2, CCS, CHADEMO |
| maxPowerKw | Float | Puissance maximale en kW |
| status | Enum | AVAILABLE, RESERVED, CHARGING, MAINTENANCE, OFFLINE |
| lastStatusChange | DateTime | Dernier changement de statut |
| ocppIdentifier | String | Identifiant OCPP de la borne |

---

### 3.4 Module 3 : Reservation Intelligente (Slot Booking)

#### 3.4.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| RES-01 | Reserver un creneau sur une borne disponible | P0 |
| RES-02 | Verification automatique des conflits (pas de double reservation) | P0 |
| RES-03 | Duree maximale de reservation configurable (defaut: 4h) | P0 |
| RES-04 | Limite de reservations actives par utilisateur (defaut: 1) | P0 |
| RES-05 | Annulation de reservation | P0 |
| RES-06 | Expiration automatique si l'utilisateur ne se presente pas (grace period: 15min) | P0 |
| RES-07 | File d'attente optionnelle sur bornes saturees | P2 |
| RES-08 | Politique d'equite : cooldown entre deux reservations consecutives | P1 |
| RES-09 | Vue calendrier des creneaux disponibles | P1 |
| RES-10 | Reservation recurrente (hebdomadaire) | P2 |

#### 3.4.2 Regles d'equite (Fair Access Policy)

1. **Duree max** : Un utilisateur ne peut reserver plus de X heures par jour (configurable)
2. **Cooldown** : Apres une session, attendre Y minutes avant de pouvoir re-reserver (configurable)
3. **Pas de monopole** : Maximum 1 reservation active simultanee par defaut
4. **No-show penalty** : 3 no-shows en 30 jours = restriction temporaire de 24h
5. **Liberation forcee** : Notification + penalite si depassement de 15min apres fin de session

#### 3.4.3 Cycle de vie d'une reservation

```
PENDING -> CONFIRMED -> IN_PROGRESS -> COMPLETED
    |          |              |
    v          v              v
CANCELLED   EXPIRED       OVERSTAY -> FORCE_RELEASED
```

---

### 3.5 Module 4 : Capture de Consommation OCPP

#### 3.5.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| OCPP-01 | Integration protocole OCPP 1.6-J (JSON over WebSocket) | P0 |
| OCPP-02 | Reception des messages BootNotification, StatusNotification, StartTransaction, StopTransaction, MeterValues | P0 |
| OCPP-03 | Enregistrement automatique de l'energie consommee (kWh) | P0 |
| OCPP-04 | Correlation session OCPP <-> reservation applicative | P0 |
| OCPP-05 | Simulateur OCPP pour environnements de test et demo | P0 |
| OCPP-06 | Preparation pour migration OCPP 2.0.1 (architecture extensible) | P2 |

#### 3.5.2 Messages OCPP supportes

| Message | Direction | Usage |
|---------|-----------|-------|
| BootNotification | Borne -> Serveur | Enregistrement de la borne |
| Heartbeat | Borne -> Serveur | Verification de connectivite |
| StatusNotification | Borne -> Serveur | Changement de statut |
| Authorize | Borne -> Serveur | Validation d'un badge/utilisateur |
| StartTransaction | Borne -> Serveur | Debut de session de charge |
| StopTransaction | Borne -> Serveur | Fin de session de charge |
| MeterValues | Borne -> Serveur | Donnees de consommation periodiques |
| RemoteStartTransaction | Serveur -> Borne | Demarrage a distance |
| RemoteStopTransaction | Serveur -> Borne | Arret a distance |

#### 3.5.3 Donnees de session de charge

| Champ | Type | Description |
|-------|------|-------------|
| id | UUID | Identifiant unique |
| bookingId | UUID | Reservation associee |
| userId | UUID | Utilisateur |
| stationId | UUID | Borne utilisee |
| transactionId | Integer | ID transaction OCPP |
| startedAt | DateTime | Debut effectif de charge |
| endedAt | DateTime | Fin effective de charge |
| energyConsumedKwh | Float | Energie totale consommee |
| maxPowerReachedKw | Float | Puissance maximale atteinte |
| status | Enum | STARTED, IN_PROGRESS, COMPLETED, ERROR |

---

### 3.6 Module 5 : Notifications & Rappels Intelligents

#### 3.6.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| NOTIF-01 | Rappel 15 minutes avant le debut de la reservation | P0 |
| NOTIF-02 | Alerte a la fin de la session (charge terminee) | P0 |
| NOTIF-03 | Notification de depassement (liberation tardive) | P0 |
| NOTIF-04 | Notification de disponibilite (file d'attente) | P1 |
| NOTIF-05 | Canal : notification in-app (WebSocket push) | P0 |
| NOTIF-06 | Canal : email | P1 |
| NOTIF-07 | Canal : Microsoft Teams (webhook) | P2 |
| NOTIF-08 | Preferences de notification par utilisateur | P1 |
| NOTIF-09 | Historique des notifications | P1 |

#### 3.6.2 Types de notifications

| Type | Declencheur | Message |
|------|-------------|---------|
| REMINDER_BEFORE | T-15min avant reservation | "Votre reservation sur {borne} commence dans 15 minutes" |
| SESSION_STARTED | StartTransaction OCPP | "La charge a demarre sur {borne}" |
| SESSION_COMPLETED | StopTransaction OCPP | "Charge terminee : {kWh} consommes. Merci de liberer la borne." |
| OVERSTAY_WARNING | T+5min apres fin session | "Votre session est terminee depuis 5 min. Veuillez liberer la borne." |
| OVERSTAY_PENALTY | T+15min apres fin session | "Penalite appliquee. Veuillez liberer la borne immediatement." |
| SPOT_AVAILABLE | Borne liberee + file d'attente | "Une borne est disponible ! Reservez maintenant." |
| BOOKING_CONFIRMED | Reservation validee | "Reservation confirmee : {borne} le {date} de {heure_debut} a {heure_fin}" |
| BOOKING_CANCELLED | Annulation | "Votre reservation sur {borne} a ete annulee." |

---

### 3.7 Module 6 : Reporting & Sustainability

#### 3.7.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| RPT-01 | Dashboard de consommation par utilisateur | P0 |
| RPT-02 | Dashboard de consommation par borne | P0 |
| RPT-03 | Taux d'utilisation des bornes (par jour/semaine/mois) | P0 |
| RPT-04 | Heures de pointe et heures creuses | P1 |
| RPT-05 | Rapport ESG : economies CO2 estimees vs vehicule thermique | P1 |
| RPT-06 | Export PDF/CSV des rapports | P1 |
| RPT-07 | Rapport personnalise par periode | P1 |
| RPT-08 | KPIs temps reel sur dashboard admin | P0 |

#### 3.7.2 Indicateurs cles (KPIs)

| KPI | Formule | Affichage |
|-----|---------|-----------|
| Taux d'utilisation | (heures occupees / heures disponibles) x 100 | % par borne, global |
| Energie totale | Somme energyConsumedKwh | kWh par periode |
| Sessions par jour | Count sessions par jour | Nombre |
| Duree moyenne | Avg(endedAt - startedAt) | Minutes |
| CO2 evite | energyKwh x facteur_emission_evitee | kg CO2 |
| No-show rate | (reservations expirees / total reservations) x 100 | % |
| Peak hours | Top 3 heures avec le plus de sessions | Heures |
| Equite index | Ecart-type sessions par utilisateur | Score |

#### 3.7.3 Rapport ESG/Sustainability

Calcul des economies carbone :
- Hypothese : 1 kWh de recharge EV evite environ 0.2 kg CO2 par rapport a un vehicule thermique equivalent
- Facteur configurable par l'administrateur
- Affichage mensuel et annuel cumule

---

### 3.8 Module 7 : Couche IA Responsable

#### 3.8.1 Exigences fonctionnelles

| ID | Exigence | Priorite |
|----|----------|----------|
| IA-01 | Prediction des heures de forte utilisation (time-series) | P1 |
| IA-02 | Recommandation du meilleur creneau pour l'utilisateur | P1 |
| IA-03 | Detection de patterns d'usage anormaux | P2 |
| IA-04 | Generation automatique de rapports textuels (LLM) | P1 |
| IA-05 | Assistant conversationnel pour l'admin | P2 |
| IA-06 | Scoring d'equite et suggestions d'amelioration | P2 |
| IA-07 | Prediction de la demande pour planification capacitaire | P2 |

#### 3.8.2 Modeles IA

| Fonctionnalite | Approche technique | Donnees en entree |
|----------------|-------------------|-------------------|
| Prediction pics | Time-series forecasting (Prophet / ARIMA / simple ML) | Historique sessions, jour semaine, meteo |
| Recommandation creneaux | Rule-based + scoring | Historique utilisateur, disponibilite prevue |
| Detection anomalies | Statistical outlier detection | Duree sessions, consommation |
| Rapports textuels | LLM API (Claude / GPT) | KPIs agreges, donnees periodes |
| Assistant admin | RAG + LLM | Base de connaissances, donnees temps reel |

#### 3.8.3 Principes d'IA Responsable

- **Transparence** : L'utilisateur voit pourquoi un creneau est recommande
- **Equite** : Les recommandations ne favorisent pas systematiquement certains utilisateurs
- **Explicabilite** : Les predictions affichent un score de confiance
- **Controle humain** : L'admin peut desactiver/ajuster les recommandations IA
- **Privacy** : Les modeles n'utilisent que des donnees anonymisees pour l'entrainement

---

## 4. Architecture Technique

### 4.1 Vue d'ensemble

```
+-----------------------------------------------------------+
|                     FRONTEND (SPA)                         |
|              Angular 17+ / React 18+                      |
|          Material UI / PrimeNG / Tailwind                 |
+----------------------------+------------------------------+
                             |
                     HTTPS / WSS
                             |
+----------------------------v------------------------------+
|                   API GATEWAY / BFF                        |
|              (Spring Cloud Gateway / Nginx)                |
+----------------------------+------------------------------+
                             |
+----------------------------v------------------------------+
|              BACKEND - Spring Boot 3.x                    |
|           Architecture Hexagonale                         |
|                                                           |
|  +----------+  +----------+  +----------+  +----------+  |
|  |  Auth    |  | Booking  |  | Charger  |  |  OCPP    |  |
|  |  Module  |  | Module   |  | Module   |  |  Module  |  |
|  +----------+  +----------+  +----------+  +----------+  |
|                                                           |
|  +----------+  +----------+  +----------+  +----------+  |
|  |  Notif   |  | Report   |  |   AI     |  |  Config  |  |
|  |  Module  |  | Module   |  |  Module  |  |  Module  |  |
|  +----------+  +----------+  +----------+  +----------+  |
|                                                           |
+----+----------+----------+----------+----------+----------+
     |          |          |          |          |
     v          v          v          v          v
+--------+ +--------+ +--------+ +--------+ +--------+
|PostgreSQL| | Redis  | | Kafka/ | |  OCPP  | |  LLM   |
|          | | Cache  | |RabbitMQ| | Bornes | |  API   |
+--------+ +--------+ +--------+ +--------+ +--------+
```

### 4.2 Architecture Hexagonale (Ports & Adapters)

```
com.nexcharge
├── NexChargeApplication.java
│
├── domain
│   ├── model
│   │   ├── ChargingStation.java
│   │   ├── Booking.java
│   │   ├── ChargingSession.java
│   │   ├── User.java
│   │   ├── Notification.java
│   │   └── ConsumptionReport.java
│   ├── valueobject
│   │   ├── StationStatus.java
│   │   ├── BookingStatus.java
│   │   ├── Location.java
│   │   ├── ConnectorType.java
│   │   ├── EnergyConsumption.java
│   │   └── TimeSlot.java
│   ├── event
│   │   ├── BookingCreatedEvent.java
│   │   ├── SessionStartedEvent.java
│   │   ├── SessionCompletedEvent.java
│   │   └── StationStatusChangedEvent.java
│   ├── policy
│   │   ├── FairAccessPolicy.java
│   │   ├── BookingConflictPolicy.java
│   │   └── OverstayPolicy.java
│   ├── service
│   │   ├── BookingDomainService.java
│   │   └── ChargingDomainService.java
│   └── exception
│       ├── BookingConflictException.java
│       ├── StationNotAvailableException.java
│       └── FairAccessViolationException.java
│
├── application
│   ├── port
│   │   ├── in
│   │   │   ├── CreateBookingUseCase.java
│   │   │   ├── CancelBookingUseCase.java
│   │   │   ├── GetStationAvailabilityUseCase.java
│   │   │   ├── StartChargingSessionUseCase.java
│   │   │   ├── StopChargingSessionUseCase.java
│   │   │   ├── GetConsumptionReportUseCase.java
│   │   │   ├── GetAiRecommendationUseCase.java
│   │   │   └── ManageNotificationsUseCase.java
│   │   └── out
│   │       ├── SaveBookingPort.java
│   │       ├── LoadBookingPort.java
│   │       ├── SaveChargingSessionPort.java
│   │       ├── LoadChargingStationPort.java
│   │       ├── PublishEventPort.java
│   │       ├── SendNotificationPort.java
│   │       ├── OcppCommandPort.java
│   │       ├── AiPredictionPort.java
│   │       └── CachePort.java
│   ├── command
│   │   ├── CreateBookingCommand.java
│   │   ├── CancelBookingCommand.java
│   │   └── StartSessionCommand.java
│   ├── query
│   │   ├── GetStationsQuery.java
│   │   ├── GetBookingsQuery.java
│   │   ├── GetReportQuery.java
│   │   └── GetRecommendationQuery.java
│   ├── service
│   │   ├── BookingApplicationService.java
│   │   ├── ChargingSessionApplicationService.java
│   │   ├── ReportingApplicationService.java
│   │   ├── NotificationApplicationService.java
│   │   └── AiApplicationService.java
│   ├── dto
│   │   └── (Data Transfer Objects)
│   └── mapper
│       └── (Application-level mappers)
│
├── adapter
│   ├── in
│   │   ├── web
│   │   │   ├── controller
│   │   │   │   ├── BookingController.java
│   │   │   │   ├── StationController.java
│   │   │   │   ├── SessionController.java
│   │   │   │   ├── ReportController.java
│   │   │   │   ├── NotificationController.java
│   │   │   │   ├── AiController.java
│   │   │   │   └── AdminController.java
│   │   │   ├── request / response / mapper
│   │   │   └── websocket
│   │   │       └── StationStatusWebSocketHandler.java
│   │   ├── messaging
│   │   │   └── OcppMessageListener.java
│   │   └── scheduler
│   │       ├── BookingExpirationScheduler.java
│   │       ├── NotificationScheduler.java
│   │       └── ReportGenerationScheduler.java
│   │
│   └── out
│       ├── persistence
│       │   ├── entity / repository / adapter / mapper
│       ├── messaging
│       │   ├── producer (EventPublisherAdapter)
│       │   └── consumer
│       ├── client
│       │   ├── OcppClientAdapter.java
│       │   ├── LlmClientAdapter.java
│       │   └── EmailClientAdapter.java
│       ├── cache
│       │   └── RedisStationCacheAdapter.java
│       └── notification
│           ├── InAppNotificationAdapter.java
│           ├── EmailNotificationAdapter.java
│           └── TeamsWebhookNotificationAdapter.java
│
└── config
    ├── SecurityConfig.java (SSO / OAuth2)
    ├── WebSocketConfig.java
    ├── CacheConfig.java
    ├── SchedulerConfig.java
    ├── OcppConfig.java
    └── AiConfig.java
```

### 4.3 Stack Technique

| Couche | Technologie | Justification |
|--------|-------------|---------------|
| **Backend** | Java 21 + Spring Boot 3.3+ | Robustesse, ecosysteme enterprise, support LTS |
| **Securite** | Spring Security OAuth2 + SSO | Integration native IdP enterprise |
| **Base de donnees** | PostgreSQL 16 | Fiabilite, performances, JSON support |
| **Cache** | Redis 7 | Performance temps reel, pub/sub |
| **Messaging** | RabbitMQ / Kafka | Decouplage, fiabilite evenementielle |
| **Temps reel** | WebSocket (STOMP) | Push notifications, statut live |
| **OCPP** | Java OCPP library + WebSocket | Standard industriel bornes EV |
| **Frontend** | Angular 17+ ou React 18+ | SPA moderne, TypeScript, composants riches |
| **Charts** | Chart.js / Recharts / Apache ECharts | Visualisation donnees |
| **IA** | Python FastAPI (microservice) ou Spring AI | ML predictions + LLM integration |
| **API Doc** | OpenAPI 3.0 / Swagger UI | Documentation interactive |
| **Containerisation** | Docker + Docker Compose | Portabilite, reproductibilite |
| **Orchestration** | Kubernetes (optionnel) / Docker Compose | Production scaling |
| **CI/CD** | GitHub Actions / GitLab CI | Automatisation build/test/deploy |
| **Monitoring** | Prometheus + Grafana + ELK | Observabilite production |

### 4.4 Configuration SSO

#### 4.4.1 Fournisseurs supportes

| IdP | Protocole | Configuration |
|-----|-----------|---------------|
| Azure AD (Entra ID) | OpenID Connect | Tenant ID, Client ID, Client Secret |
| Okta | OpenID Connect | Issuer URL, Client credentials |
| Keycloak | OpenID Connect / SAML 2.0 | Realm, Client configuration |

#### 4.4.2 Configuration Spring Security OAuth2

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          azure:
            client-id: ${AZURE_CLIENT_ID}
            client-secret: ${AZURE_CLIENT_SECRET}
            scope: openid, profile, email
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
        provider:
          azure:
            issuer-uri: https://login.microsoftonline.com/${AZURE_TENANT_ID}/v2.0
            authorization-uri: https://login.microsoftonline.com/${AZURE_TENANT_ID}/oauth2/v2.0/authorize
            token-uri: https://login.microsoftonline.com/${AZURE_TENANT_ID}/oauth2/v2.0/token
            user-info-uri: https://graph.microsoft.com/oidc/userinfo
            user-name-attribute: preferred_username
```

#### 4.4.3 Mapping des roles

Les roles applicatifs sont mappes depuis les groupes/claims de l'IdP :
- Claim `groups` ou `roles` dans le token ID
- Table de correspondance configurable (groupe IdP -> role applicatif)
- Role par defaut : USER

---

## 5. Modele de Donnees

### 5.1 Diagramme Entite-Relation

```
+------------------+       +------------------+       +------------------+
|      USER        |       | CHARGING_STATION |       |     BOOKING      |
+------------------+       +------------------+       +------------------+
| id (UUID) PK     |       | id (UUID) PK     |       | id (UUID) PK     |
| external_id      |       | name             |       | user_id FK        |
| email            |       | location         |       | station_id FK     |
| firstname        |       | floor            |       | start_time        |
| lastname         |       | connector_type   |       | end_time          |
| role             |       | max_power_kw     |       | status            |
| created_at       |       | status           |       | created_at        |
| last_login       |       | ocpp_identifier  |       | cancelled_at      |
+------------------+       | last_status_chg  |       | no_show           |
        |                  | created_at       |       +------------------+
        |                  +------------------+              |
        |                         |                         |
        |    +--------------------+-------------------------+
        |    |                    |
        v    v                    v
+------------------+       +------------------+
| CHARGING_SESSION |       |   NOTIFICATION   |
+------------------+       +------------------+
| id (UUID) PK     |       | id (UUID) PK     |
| booking_id FK    |       | user_id FK        |
| user_id FK       |       | type              |
| station_id FK    |       | title             |
| transaction_id   |       | message           |
| started_at       |       | channel           |
| ended_at         |       | sent_at           |
| energy_kwh       |       | read_at           |
| max_power_kw     |       | status            |
| meter_values JSON|       +------------------+
| status           |
+------------------+
        |
        v
+------------------+       +------------------+
| CONSUMPTION_RPT  |       | FAIR_ACCESS_LOG  |
+------------------+       +------------------+
| id (UUID) PK     |       | id (UUID) PK     |
| period_start     |       | user_id FK        |
| period_end       |       | event_type        |
| total_energy_kwh |       | description       |
| total_sessions   |       | penalty_until     |
| avg_duration_min |       | created_at        |
| co2_avoided_kg   |       +------------------+
| report_type      |
| generated_at     |
+------------------+

+------------------+
| SYSTEM_CONFIG    |
+------------------+
| key              |
| value            |
| description      |
| updated_at       |
| updated_by       |
+------------------+
```

### 5.2 Index recommandes

```sql
CREATE INDEX idx_booking_user_id ON booking(user_id);
CREATE INDEX idx_booking_station_time ON booking(station_id, start_time, end_time);
CREATE INDEX idx_booking_status ON booking(status);
CREATE INDEX idx_session_user_id ON charging_session(user_id);
CREATE INDEX idx_session_station_id ON charging_session(station_id);
CREATE INDEX idx_session_started_at ON charging_session(started_at);
CREATE INDEX idx_notification_user_status ON notification(user_id, status);
CREATE INDEX idx_station_status ON charging_station(status);
CREATE INDEX idx_station_location ON charging_station(location);
```

---

## 6. API REST - Specification

### 6.1 Endpoints principaux

#### Authentification
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /oauth2/authorization/{provider} | Initier le flux SSO |
| GET | /login/oauth2/code/{provider} | Callback SSO |
| POST | /api/v1/auth/logout | Deconnexion |
| GET | /api/v1/auth/me | Profil utilisateur connecte |

#### Bornes
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/v1/stations | Liste des bornes (filtrable) |
| GET | /api/v1/stations/{id} | Detail d'une borne |
| GET | /api/v1/stations/{id}/availability | Creneaux disponibles |
| PUT | /api/v1/stations/{id}/status | [ADMIN] Changer statut |
| POST | /api/v1/stations | [ADMIN] Creer une borne |
| PUT | /api/v1/stations/{id} | [ADMIN] Modifier une borne |

#### Reservations
| Methode | Endpoint | Description |
|---------|----------|-------------|
| POST | /api/v1/bookings | Creer une reservation |
| GET | /api/v1/bookings | Mes reservations |
| GET | /api/v1/bookings/{id} | Detail reservation |
| DELETE | /api/v1/bookings/{id} | Annuler reservation |
| GET | /api/v1/bookings/admin/all | [ADMIN] Toutes les reservations |

#### Sessions de charge
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/v1/sessions | Mes sessions |
| GET | /api/v1/sessions/{id} | Detail session |
| GET | /api/v1/sessions/active | Session active de l'utilisateur |
| GET | /api/v1/sessions/admin/all | [ADMIN] Toutes les sessions |

#### Rapports
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/v1/reports/consumption | Consommation par periode |
| GET | /api/v1/reports/utilization | Taux d'utilisation |
| GET | /api/v1/reports/sustainability | Rapport ESG |
| GET | /api/v1/reports/export | Export CSV/PDF |
| GET | /api/v1/reports/dashboard | KPIs dashboard |

#### Notifications
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/v1/notifications | Mes notifications |
| PUT | /api/v1/notifications/{id}/read | Marquer comme lue |
| PUT | /api/v1/notifications/preferences | Preferences |

#### IA
| Methode | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/v1/ai/recommendations | Creneaux recommandes |
| GET | /api/v1/ai/predictions/peak-hours | Prediction heures de pointe |
| POST | /api/v1/ai/reports/generate | Generer rapport textuel |
| POST | /api/v1/ai/assistant | [ADMIN] Question a l'assistant |

### 6.2 WebSocket Endpoints

| Endpoint | Description |
|----------|-------------|
| /ws/stations | Statut temps reel des bornes |
| /ws/notifications | Push notifications utilisateur |
| /ws/sessions | Mise a jour sessions en cours |

### 6.3 Format de reponse standard

```json
{
  "success": true,
  "data": { },
  "meta": {
    "timestamp": "2026-05-21T10:30:00Z",
    "requestId": "uuid"
  },
  "pagination": {
    "page": 0,
    "size": 20,
    "totalElements": 150,
    "totalPages": 8
  }
}
```

### 6.4 Format d'erreur standard

```json
{
  "success": false,
  "error": {
    "code": "BOOKING_CONFLICT",
    "message": "La borne est deja reservee sur ce creneau",
    "details": {
      "stationId": "uuid",
      "conflictingBookingId": "uuid",
      "requestedSlot": { "start": "...", "end": "..." }
    }
  },
  "meta": {
    "timestamp": "2026-05-21T10:30:00Z",
    "requestId": "uuid"
  }
}
```

---

## 7. Exigences Non-Fonctionnelles

### 7.1 Performance

| Exigence | Cible | Mesure |
|----------|-------|--------|
| Temps de reponse API (P95) | < 200ms | APM monitoring |
| Temps de reponse API (P99) | < 500ms | APM monitoring |
| Latence WebSocket push | < 100ms | Custom metric |
| Temps de chargement page (FCP) | < 1.5s | Lighthouse |
| Concurrent users supportes | 500+ | Load test |
| Disponibilite (SLA) | 99.5% | Uptime monitoring |

### 7.2 Securite

| Exigence | Implementation |
|----------|----------------|
| Authentification | SSO via OpenID Connect (pas de mots de passe locaux) |
| Autorisation | RBAC via Spring Security + annotations |
| Transport | HTTPS/TLS 1.3 obligatoire |
| Tokens | JWT signe RS256, expiration 15min access / 7j refresh |
| CORS | Whitelist stricte des origines autorisees |
| Rate limiting | 100 req/min par utilisateur, 10 req/min sur auth |
| Input validation | Bean Validation (JSR 380) sur tous les endpoints |
| SQL Injection | Parametrized queries via JPA |
| XSS | Content Security Policy + sanitization |
| CSRF | Double-submit cookie pattern |
| Secrets | Vault / env variables, jamais en clair dans le code |
| Audit trail | Log de toutes les actions sensibles |
| OWASP Top 10 | Couverture systematique |

### 7.3 Fiabilite & Resilience

| Exigence | Implementation |
|----------|----------------|
| Retry automatique | Resilience4j (circuit breaker, retry, bulkhead) |
| Idempotence | Idempotency key sur les operations d'ecriture |
| Graceful degradation | Mode degrade si OCPP/IA indisponible |
| Data backup | Backup PostgreSQL quotidien automatise |
| Health checks | /actuator/health avec checks custom |

### 7.4 Observabilite

| Composant | Outil | Usage |
|-----------|-------|-------|
| Logs structurees | ELK Stack (Elasticsearch, Logstash, Kibana) | Centralisation logs |
| Metriques | Prometheus + Grafana | Dashboards operationnels |
| Traces distribuees | OpenTelemetry + Jaeger | Suivi requetes inter-services |
| Alerting | Prometheus Alertmanager | Notifications ops |
| APM | Spring Boot Actuator | Sante applicative |

### 7.5 Scalabilite

- Architecture stateless (pas de session serveur, JWT)
- Cache distribue Redis pour les donnees chaudes
- Horizontal scaling via container orchestration
- Database connection pooling (HikariCP)
- Event-driven pour les traitements asynchrones

---

## 8. Deploiement & Infrastructure

### 8.1 Environnements

| Environnement | Usage | Infrastructure |
|---------------|-------|----------------|
| Local (dev) | Developpement | Docker Compose |
| Staging | Tests integration, UAT | Cloud VM / Container |
| Production | Utilisateurs finaux | Cloud managed services |

### 8.2 Architecture de deploiement (Production)

```
                    +------------------+
                    |   Load Balancer  |
                    |   (Nginx/ALB)    |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
     +--------v--------+          +--------v--------+
     |  Frontend SPA   |          |  Backend API    |
     |  (Nginx static) |          |  (Spring Boot)  |
     |  Port 443       |          |  Port 8080 x N  |
     +-----------------+          +--------+--------+
                                           |
              +----------------------------+----------------------------+
              |              |              |              |             |
     +--------v---+  +------v-----+  +-----v------+  +---v--------+  +v--------+
     | PostgreSQL |  |   Redis    |  | RabbitMQ   |  | AI Service |  | OCPP GW |
     | (Primary + |  |  (Cluster) |  | (Cluster)  |  | (FastAPI)  |  |(WS srv) |
     |  Replica)  |  +------------+  +------------+  +------------+  +---------+
     +------------+
```

### 8.3 Docker Compose (Production-ready)

```yaml
services:
  # Backend API
  nexcharge-api:
    image: nexcharge/api:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DATABASE_URL=jdbc:postgresql://db:5432/nexcharge
      - REDIS_HOST=redis
      - RABBITMQ_HOST=rabbitmq
      - SSO_CLIENT_ID=${SSO_CLIENT_ID}
      - SSO_CLIENT_SECRET=${SSO_CLIENT_SECRET}
      - SSO_ISSUER_URI=${SSO_ISSUER_URI}
    depends_on:
      - db
      - redis
      - rabbitmq
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 1G
          cpus: "1.0"

  # Frontend
  nexcharge-frontend:
    image: nexcharge/frontend:latest
    ports:
      - "443:443"
      - "80:80"
    depends_on:
      - nexcharge-api

  # Database
  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=nexcharge
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Cache
  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redisdata:/data

  # Message Broker
  rabbitmq:
    image: rabbitmq:3-management-alpine
    environment:
      - RABBITMQ_DEFAULT_USER=${RABBITMQ_USER}
      - RABBITMQ_DEFAULT_PASS=${RABBITMQ_PASSWORD}

  # AI Service
  nexcharge-ai:
    image: nexcharge/ai-service:latest
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://${DB_USER}:${DB_PASSWORD}@db:5432/nexcharge
      - LLM_API_KEY=${LLM_API_KEY}

  # OCPP Simulator (demo/test only)
  ocpp-simulator:
    image: nexcharge/ocpp-simulator:latest
    profiles:
      - demo
    depends_on:
      - nexcharge-api

  # Monitoring
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    profiles:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    depends_on:
      - prometheus
    profiles:
      - monitoring

volumes:
  pgdata:
  redisdata:
```

### 8.4 CI/CD Pipeline

```
+--------+    +--------+    +--------+    +--------+    +--------+
|  Code  | -> | Build  | -> |  Test  | -> | Deploy | -> | Verify |
|  Push  |    |  & Lint|    |  Suite |    | Staging|    | & Prod |
+--------+    +--------+    +--------+    +--------+    +--------+
                  |              |              |              |
                  v              v              v              v
             Compile        Unit Tests     Deploy to      Smoke tests
             Checkstyle     Integration    Staging env    Manual approval
             Docker build   E2E Tests      Run migrations Deploy to prod
             Push registry  Security scan  Smoke tests    Health checks
```

### 8.5 Checklist Production-Ready

| Categorie | Element | Status |
|-----------|---------|--------|
| **Securite** | HTTPS enforce | Requis |
| **Securite** | Secrets en env vars / Vault | Requis |
| **Securite** | CORS configure | Requis |
| **Securite** | Rate limiting actif | Requis |
| **Fiabilite** | Health checks configures | Requis |
| **Fiabilite** | Graceful shutdown | Requis |
| **Fiabilite** | Database migrations (Flyway/Liquibase) | Requis |
| **Fiabilite** | Backup automatise | Requis |
| **Observabilite** | Logs structures JSON | Requis |
| **Observabilite** | Metriques Prometheus | Requis |
| **Observabilite** | Alertes configurees | Requis |
| **Performance** | Connection pooling | Requis |
| **Performance** | Cache Redis actif | Requis |
| **Performance** | Pagination sur tous les listings | Requis |
| **DevOps** | Dockerfile optimise (multi-stage) | Requis |
| **DevOps** | docker-compose prod | Requis |
| **DevOps** | CI/CD pipeline | Requis |
| **DevOps** | Environnement staging | Requis |
| **Documentation** | API Swagger/OpenAPI | Requis |
| **Documentation** | README deploiement | Requis |

---

## 9. Tests

### 9.1 Strategie de test

| Niveau | Couverture cible | Outils |
|--------|------------------|--------|
| Tests unitaires (domaine) | > 90% | JUnit 5, Mockito |
| Tests unitaires (application) | > 80% | JUnit 5, Mockito |
| Tests integration (adapters) | > 70% | Testcontainers, Spring Boot Test |
| Tests API (controllers) | 100% endpoints | MockMvc, RestAssured |
| Tests E2E | Scenarios critiques | Cypress / Playwright |
| Tests performance | Load scenarios | Gatling / k6 |
| Tests securite | OWASP checks | OWASP ZAP, dependency-check |

### 9.2 Scenarios de test critiques

1. **Reservation sans conflit** : Creer une reservation valide
2. **Detection conflit** : Refuser une reservation qui chevauche une existante
3. **Politique d'equite** : Refuser si l'utilisateur depasse sa limite
4. **Expiration no-show** : Verifier l'annulation automatique apres grace period
5. **Session OCPP** : Demarrer/arreter une session et verifier la consommation
6. **Notification push** : Verifier la reception WebSocket
7. **Temps reel** : Changement de statut borne propage en < 1s
8. **SSO flow** : Login complet via IdP et obtention du JWT
9. **Concurrence** : 2 utilisateurs reservent le meme creneau simultanement

---

## 10. Livrables

### 10.1 Livrables techniques

| Livrable | Description |
|----------|-------------|
| Code source backend | Spring Boot, architecture hexagonale |
| Code source frontend | SPA Angular/React |
| Code source AI service | Python FastAPI |
| OCPP Simulator | Simulateur pour demo et tests |
| Docker Compose | Configuration complete multi-services |
| Scripts migration DB | Flyway/Liquibase scripts |
| Pipeline CI/CD | Configuration GitHub Actions / GitLab CI |
| Configuration monitoring | Prometheus rules, Grafana dashboards |
| Documentation API | OpenAPI 3.0 spec |
| Documentation deploiement | Guide ops avec procedures |

### 10.2 Livrables documentaires

| Livrable | Description |
|----------|-------------|
| Ce cahier des charges | Specification fonctionnelle et technique |
| Guide utilisateur | Manuel d'utilisation pour les collaborateurs |
| Guide administrateur | Configuration et administration |
| Runbook operationnel | Procedures de maintenance et incidents |

---

## 11. Planning previsionnel

### Phase 1 : Fondations (Semaine 1-2)

- Setup projet, CI/CD, Docker
- Implementation SSO / securite
- Modele de donnees + migrations
- CRUD bornes + API de base
- Structure frontend + routing + auth

### Phase 2 : Core Business (Semaine 3-4)

- Systeme de reservation complet
- Politique d'equite
- Integration OCPP (simulateur + gateway)
- Sessions de charge
- Dashboard utilisateur

### Phase 3 : Intelligence (Semaine 5-6)

- Notifications temps reel (WebSocket)
- Module reporting + KPIs
- Couche IA (predictions, recommandations)
- Dashboard admin

### Phase 4 : Production (Semaine 7-8)

- Tests de charge et optimisation
- Security audit
- Documentation complete
- Deploiement staging puis production
- Formation utilisateurs

---

## 12. Risques et Mitigations

| Risque | Probabilite | Impact | Mitigation |
|--------|-------------|--------|------------|
| Integration IdP complexe | Moyenne | Haut | Utiliser Keycloak en fallback, tester tot |
| Latence OCPP en conditions reelles | Moyenne | Moyen | Simulateur d'abord, integration graduelle |
| Performance sous charge | Faible | Haut | Load tests en phase 4, scaling horizontal |
| Precision predictions IA | Moyenne | Faible | Commencer rule-based, ML en evolution |
| Adoption utilisateurs | Moyenne | Moyen | UX soignee, onboarding guide, demo scenariee |
| Connectivite bornes physiques | Haute | Moyen | Mode degrade, retry, alertes ops |

---

## 13. Criteres d'acceptation

La plateforme sera consideree production-ready lorsque :

1. L'authentification SSO fonctionne de bout en bout avec l'IdP d'entreprise
2. Un utilisateur peut reserver, voir sa session, recevoir des notifications
3. Un admin voit le dashboard complet avec KPIs temps reel
4. La politique d'equite empeche la monopolisation
5. Les donnees OCPP sont capturees automatiquement (ou simulees de facon realiste)
6. Les rapports de consommation et sustainability sont generes
7. L'IA fournit des recommandations de creneaux pertinentes
8. Le temps de reponse API est < 200ms (P95)
9. Le systeme supporte 500 utilisateurs concurrents
10. Le deploiement est automatise et reproductible
11. Le monitoring et les alertes sont operationnels
12. La documentation est complete et a jour

---

## 14. Glossaire

| Terme | Definition |
|-------|-----------|
| **EV** | Electric Vehicle - Vehicule electrique |
| **OCPP** | Open Charge Point Protocol - Protocole standard de communication avec les bornes |
| **SSO** | Single Sign-On - Authentification unique |
| **IdP** | Identity Provider - Fournisseur d'identite (Azure AD, Okta, Keycloak) |
| **JWT** | JSON Web Token - Token d'authentification |
| **ESG** | Environmental, Social, Governance - Criteres extra-financiers |
| **kWh** | Kilowatt-heure - Unite d'energie |
| **RBAC** | Role-Based Access Control - Controle d'acces par roles |
| **SPA** | Single Page Application |
| **WebSocket** | Protocole de communication bidirectionnelle temps reel |
| **Fair Access** | Politique d'equite d'acces aux bornes |
| **No-show** | Utilisateur qui ne se presente pas a sa reservation |
| **Grace period** | Delai de tolerance avant expiration d'une reservation |
| **Overstay** | Depassement de la duree de session reservee |

---

*Document redige dans le cadre du hackathon NEX Tower & NEXTERACOM - Plateforme NEXCharge AI*
