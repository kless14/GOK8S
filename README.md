# GOK8S - Game Of Kubernetes & Container Orchestration

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos-lightgrey.svg)

**GOK8S** est un laboratoire d'apprentissage pratique pour la virtualisation, conteneurisation et orchestration. Inspiré par [GOAD](https://github.com/Orange-Cyberdefense/GOAD), ce projet fournit plusieurs environnements préconfigurés pour apprendre et pratiquer :

- Kubernetes (K8s)
- Docker & Docker Swarm
- Vagrant
- Technologies de conteneurisation et orchestration

## 🆕 GOTK8S - Game Of Thrones Kubernetes

**Nouveau !** Un environnement d'apprentissage immersif basé sur l'univers Game of Thrones avec des applications réelles pour apprendre Kubernetes.

👉 **[Voir GOTK8S_PROJECT.md](GOTK8S_PROJECT.md)** pour l'architecture complète
👉 **[Quick Start GOTK8S](GOTK8S_QUICKSTART.md)** pour déployer The North
👉 **[Scénario 1: Winter is Coming](scenarios/01-winter-is-coming/README.md)** - Premier tutoriel complet

### Les Sept Royaumes (Microservices)

- **The North** 🐺 - Système de messagerie (Ravens) - [DISPONIBLE]
- **Dorne** ☀️ - Service de commerce - [EN DÉVELOPPEMENT]
- **The Reach** 🌹 - Gestion des ressources - [PLANIFIÉ]
- **The Vale** 🦅 - Authentification - [PLANIFIÉ]
- Et plus encore...

## Architecture

Le projet propose plusieurs variantes de laboratoires :

### 1. **K8S-CLUSTER** (Cluster Kubernetes complet)
- 1 nœud master (control plane)
- 2 nœuds worker
- Réseau CNI (Calico/Flannel)
- Dashboard Kubernetes
- Exemples d'applications déployées

### 2. **DOCKER-SWARM** (Cluster Docker Swarm)
- 1 nœud manager
- 2 nœuds worker
- Visualizer, Portainer
- Stack d'exemples (NGINX, Redis, etc.)

### 3. **MINILAB** (Configuration minimale)
- 1 machine avec Docker + K3s (Kubernetes léger)
- Idéal pour machines avec ressources limitées

## Prérequis

### Logiciels requis

- [VirtualBox](https://www.virtualbox.org/) >= 6.1 ou [VMware Workstation](https://www.vmware.com/)
- [Vagrant](https://www.vagrantup.com/) >= 2.3
- [Ansible](https://www.ansible.com/) >= 2.10 (optionnel mais recommandé)
- Au moins 8 Go de RAM disponible (16 Go recommandé pour K8S-CLUSTER)
- 40 Go d'espace disque libre

### Système d'exploitation

- Linux (Ubuntu 20.04+, Debian 11+, Fedora 35+)
- macOS 11+
- Windows 10/11 avec WSL2

## Installation rapide

### 1. Cloner le dépôt

```bash
git clone https://github.com/votre-username/GOK8S.git
cd GOK8S
```

### 2. Choisir un laboratoire

#### Option A : Cluster Kubernetes complet

```bash
cd vagrant/k8s-cluster
vagrant up
```

#### Option B : Docker Swarm

```bash
cd vagrant/docker-swarm
vagrant up
```

#### Option C : Minilab (ressources limitées)

```bash
cd vagrant/minilab
vagrant up
```

### 3. Accéder aux environnements

Après le déploiement :

```bash
# SSH dans une machine
vagrant ssh master  # ou worker1, worker2, etc.

# Vérifier le cluster K8s
vagrant ssh master
kubectl get nodes
kubectl get pods --all-namespaces

# Vérifier Docker Swarm
vagrant ssh manager
docker node ls
```

## Structure du projet

```
GOK8S/
├── README.md
├── LICENSE
├── .gitignore
├── vagrant/
│   ├── k8s-cluster/        # Cluster Kubernetes multi-nœuds
│   │   ├── Vagrantfile
│   │   └── config.yaml
│   ├── docker-swarm/       # Cluster Docker Swarm
│   │   ├── Vagrantfile
│   │   └── config.yaml
│   └── minilab/            # Configuration minimale
│       └── Vagrantfile
├── ansible/
│   ├── playbooks/          # Playbooks d'automatisation
│   │   ├── k8s-setup.yml
│   │   ├── docker-setup.yml
│   │   └── common.yml
│   └── roles/              # Rôles Ansible
├── scripts/
│   ├── install.sh          # Script d'installation
│   ├── deploy.sh           # Script de déploiement
│   └── cleanup.sh          # Nettoyage
├── manifests/
│   ├── k8s/                # Manifestes Kubernetes
│   └── docker/             # Docker Compose files
├── docs/
│   ├── installation.md
│   ├── scenarios/          # Scénarios d'apprentissage
│   └── troubleshooting.md
└── providers/
    ├── virtualbox/
    └── vmware/
```

## Scénarios d'apprentissage

Le lab inclut plusieurs scénarios progressifs :

1. **Déploiement de base** : Déployer votre première application
2. **Scaling** : Augmenter/réduire le nombre de replicas
3. **Load Balancing** : Configuration de services et ingress
4. **Persistence** : Volumes et stockage persistant
5. **Networking** : Politiques réseau et CNI
6. **Monitoring** : Prometheus, Grafana
7. **CI/CD** : Pipeline avec GitLab/Jenkins

## Configuration avancée

### Personnaliser les ressources

Éditez le fichier [config.yaml](vagrant/k8s-cluster/config.yaml) :

```yaml
master:
  memory: 2048
  cpus: 2

workers:
  count: 2
  memory: 2048
  cpus: 2
```

### Changer le provider

```bash
# Utiliser VMware au lieu de VirtualBox
vagrant up --provider=vmware_desktop
```

## Commandes utiles

```bash
# Arrêter les machines
vagrant halt

# Détruire l'environnement
vagrant destroy -f

# Redémarrer
vagrant reload

# Provisionner à nouveau
vagrant provision

# Statut
vagrant status
```

## Dépannage

Consultez [docs/troubleshooting.md](docs/troubleshooting.md) pour les problèmes courants.

## Contribuer

Les contributions sont les bienvenues ! Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Avertissement

Ce laboratoire est conçu exclusivement à des fins éducatives et de test. Ne l'utilisez jamais en production ou exposé sur Internet sans sécurisation appropriée.

## Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## Remerciements

- Inspiré par [GOAD](https://github.com/Orange-Cyberdefense/GOAD) d'Orange Cyberdefense
- Communauté Kubernetes
- Communauté Docker

## Ressources

- [Documentation Kubernetes](https://kubernetes.io/docs/)
- [Documentation Docker](https://docs.docker.com/)
- [Documentation Vagrant](https://www.vagrantup.com/docs)
# GOK8S
