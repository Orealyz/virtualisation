# MSPR — Conception et déploiement d'une infrastructure virtualisée

> Projet réalisé dans le cadre de la MSPR Ynov Bordeaux 2025-2026.  
> Hyperviseur retenu : **Proxmox VE**

## Clients

| Dossier | Client | Secteur |
|---|---|---|
| [`metalis/`](./metalis/) | METALIS | Atelier métal/bois + e-commerce |
| [`fiducis/`](./fiducis/) | FIDUCIS | Cabinet comptable/juridique multi-sites |

## Structure du dépôt

```
mspr-infra/
├── README.md
├── metalis/
│   ├── README.md
│   ├── docs/
│   │   ├── 01-analyse-besoins.md
│   │   ├── 02-architecture.md
│   │   ├── 03-continuite-service.md
│   │   └── 04-limites-compromis.md
│   ├── schemas/
│   │   ├── architecture-logique.md
│   │   └── reseau.md
│   └── scripts/
│       ├── README.md
│       ├── setup-vm-base.sh
│       └── snapshot-backup.sh
└── fiducis/
    ├── README.md
    ├── docs/
    │   ├── 01-analyse-besoins.md
    │   ├── 02-architecture.md
    │   ├── 03-continuite-service.md
    │   └── 04-limites-compromis.md
    ├── schemas/
    │   ├── architecture-logique.md
    │   └── reseau.md
    └── scripts/
        ├── README.md
        ├── setup-vm-base.sh
        └── snapshot-backup.sh
```

## Choix techniques communs

### Hyperviseur : Proxmox VE

Les deux déploiements s'appuient sur **Proxmox VE 9.2-1**, hyperviseur de type 1 open-source basé sur KVM + LXC. Ce choix est justifié dans les docs de chaque client, mais les raisons communes sont :

- Interface web intégrée, pas de licence commerciale
- Gestion native des snapshots et sauvegardes (Proxmox Backup Server compatible)
- Réseau virtualisé via Linux Bridge / VLAN tagging
- Adapté à un mini-PC ou VPS dédié pour la démonstration

### Virtualisation vs Émulation vs Conteneurisation

| Concept | Définition simple | Cas d'usage |
|---|---|---|
| **Virtualisation** | Partage des ressources physiques entre plusieurs OS isolés via un hyperviseur | Serveurs de production isolés |
| **Émulation** | Simulation complète d'un matériel différent (plus lent) | Tests cross-plateforme, rétro-compatibilité |
| **Conteneurisation** | Isolation au niveau OS, sans hyperviseur (Docker, LXC) | Microservices, déploiements légers |

Dans ce projet, on utilise la **virtualisation KVM** (machines virtuelles complètes) pour garantir l'isolation totale entre les services et la compatibilité avec les OS existants des clients (Windows Server, Linux).

---

> **Règle essentielle rappelée par le sujet :** la qualité du raisonnement et la justification des choix comptent autant que la solution finale.
