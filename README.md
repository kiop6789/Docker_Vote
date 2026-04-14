# Docker Vote — Cats vs Dogs 🐱 vs 🐶

Application de vote multi-conteneurs déployée avec Docker, Docker Compose et Kubernetes.

## Architecture

L'application est composée de 6 services :

| Service | Rôle | Technologie |
|---|---|---|
| `proxy` | Reverse-proxy | Nginx |
| `vote` | UI de vote (×2) | Python/Flask |
| `result` | UI des résultats | Node.js |
| `worker` | Backend des votes | Java/Maven |
| `redis` | Message broker | Redis Alpine |
| `db` | Base de données | PostgreSQL 9.4 |

## Prérequis

- Docker
- Docker Compose
- kubectl
- Minikube

## Ajouter les entrées DNS

Linux : /etc/hosts
127.0.0.1 vote.votes.fr
127.0.0.1 results.votes.fr

## Lancer avec Docker Compose

```bash
docker compose up --build
```

Accéder à :
- http://vote.votes.fr — UI de vote
- http://results.votes.fr — UI des résultats

## Lancer avec Kubernetes (Minikube)

```bash
# Démarrer Minikube
minikube start

# Construire les images dans Minikube
eval $(minikube docker-env)
docker compose build

# Déployer tous les services
kubectl apply -f k8s/

# Récupérer l'IP de Minikube
minikube ip
```

Modifier `/etc/hosts` avec l'IP de Minikube :

192.168.49.2 vote.votes.fr
192.168.49.2 results.votes.fr

Accéder à :
- http://vote.votes.fr:30080
- http://results.votes.fr:30080

## Structure du projet

docker-vote/
├── vote/               # Application Python
│   └── Dockerfile
├── result/             # Application Node.js
│   └── Dockerfile
├── worker/             # Application Java Maven
│   └── Dockerfile
├── proxy/              # Reverse-proxy Nginx
│   └── Dockerfile
├── healthchecks/       # Scripts de monitoring
├── docker-compose.yml  # Stack Docker Compose
└── k8s/                # Fichiers Kubernetes
├── redis-deployment.yaml
├── redis-service.yaml
├── db-deployment.yaml
├── db-service.yaml
├── db-pvc.yaml
├── worker-deployment.yaml
├── vote-deployment.yaml
├── vote-service.yaml
├── result-deployment.yaml
├── result-service.yaml
├── proxy-deployment.yaml
└── proxy-service.yam

