# Kubernetes Deployment: Hello World Service

## Описание

Данное домашнее задание демонстрирует создание минимального сервиса в Kubernetes с использованием Deployment, Service и Ingress ресурсов.

## Архитектура

- **Application**: HTTP-сервис, отвечающий на порту 8080
- **Endpoint**: `GET /health` → `{"status": "OK"}`
- **Docker Image**: `adelgalyameev/hello_world:0.1`
- **Host**: `arch.homework`

## Структура проекта

```
.
├── deployment.yml   # Kubernetes Deployment с health-check пробами
├── service.yml      # Kubernetes Service для внутренней маршрутизации
├── ingress.yml      # Kubernetes Ingress с rewrite rules
└── README.md        # Документация
```

## Манифесты

### 1. Deployment (`deployment.yml`)

- **Реплики**: 3
- **Image**: `adelgalyameev/hello_world:0.1` (DockerHub)
- **Port**: 8080
- **Resource Limits**: CPU 100m-200m, Memory 100Mi-200Mi
- **Health Checks**:
  - **Liveness Probe**: HTTP GET `/health` (port 8080)
  - **Readiness Probe**: TCP Socket (port 8080)
  - **Startup Probe**: HTTP GET `/health` с `failureThreshold: 30`

### 2. Service (`service.yml`)

- **Type**: ClusterIP (по умолчанию)
- **Port**: 8080 → 8080
- **Selector**: `app: hello-world`

### 3. Ingress (`ingress.yml`)

Содержит два правила:

#### a) Корневой путь (`/`)

- Все запросы к `arch.homework/` направляются на сервис
- Аннотация: `nginx.ingress.kubernetes.io/rewrite-target: /`

#### b) Путь с rewrite (`/otusapp/{student}/*`) ⭐

- Запросы вида `arch.homework/otusapp/{student}/...` рерайтятся на `arch.homework/...`
- Пример: `curl arch.homework/otusapp/aeugene/health` → `arch.homework/health`
- Аннотации:
  - `nginx.ingress.kubernetes.io/use-regex: "true"`
  - `nginx.ingress.kubernetes.io/rewrite-target: /$3`
- `pathType: ImplementationSpecific` для поддержки regex


## Проверка работы

### Предварительные требования

- Minikube запущен
- Манифесты применены (`kubectl apply -f .`)

### Базовый тест

```bash
curl http://arch.homework/health
```

**Ожидаемый ответ:**

```json
{"status": "OK"}
```

### Тест со звездой ⭐ (rewrite пути)

```bash
curl http://arch.homework/otusapp/adel/health
```

**Ожидаемый ответ:**

```json
{"status": "OK"}
```
