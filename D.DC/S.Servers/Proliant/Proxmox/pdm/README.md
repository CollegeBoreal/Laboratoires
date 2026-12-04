# 🖥️ Datacenter Proxmox VE vs Proxmox Datacenter Manager (PDM)

## 🎯 What is the difference between the current PVE 9.3.1 Datacenter and the Proxmox Datacenter Manager?

<image src=images/PVE_Dashboard.png width=50% height=50% > </image>

**Non, le nœud « Datacenter » dans Proxmox VE 9.3.1 n'est pas la même chose que Proxmox Datacenter Manager (PDM).**

Le **Datacenter** visible dans l'interface Proxmox VE est simplement le conteneur de configuration principal d'un **serveur Proxmox unique ou d'un cluster Proxmox**.

**Proxmox Datacenter Manager (PDM)** est quant à lui une **solution distincte** permettant d'administrer **plusieurs clusters Proxmox et serveurs autonomes** à partir d'une seule interface Web.

---

# 📷 Ce que vous voyez actuellement dans Proxmox VE

Dans votre capture d'écran :

```text
Datacenter
 └── server1
```

Le nœud **Datacenter** contient les paramètres globaux de votre environnement Proxmox :

- 👥 Utilisateurs et permissions
- 🔑 Authentification
- 💾 Configuration du stockage
- 🔄 Tâches de sauvegarde
- ♻️ Réplication
- ❤️ Haute disponibilité (HA)
- 🌐 SDN (Software Defined Networking)
- 🔥 Pare-feu
- ⚙️ Configuration du cluster

Par exemple :

```text
Cluster A
├── node1
├── node2
└── node3
```

Le Datacenter permet de gérer tout ce qui appartient au **Cluster A**.

---

# ❌ Ce qu'il ne peut pas faire

Le Datacenter standard de Proxmox VE ne permet pas d'administrer plusieurs clusters indépendants.

Exemple :

```text
Cluster A
Cluster B
Cluster C
```

Vous devez vous connecter séparément à chaque cluster :

```text
https://cluster-a:8006
https://cluster-b:8006
https://cluster-c:8006
```

Chaque cluster possède son propre Datacenter.

---

# 🚀 Qu'est-ce que Proxmox Datacenter Manager (PDM) ?

PDM est une couche d'administration qui se situe **au-dessus** des clusters Proxmox.

Exemple :

```text
Proxmox Datacenter Manager
│
├── Cluster A
│   ├── node1
│   └── node2
│
├── Cluster B
│   ├── node3
│   └── node4
│
├── Cluster C
│   ├── node5
│   └── node6
│
└── Serveur autonome
    └── node7
```

À partir d'une seule interface, vous pouvez :

- ✅ Visualiser plusieurs clusters
- ✅ Administrer plusieurs sites
- ✅ Gérer des serveurs autonomes
- ✅ Centraliser la surveillance
- ✅ Obtenir une vue globale de l'infrastructure

---

# ⚖️ Comparaison des fonctionnalités

| Fonctionnalité | Datacenter PVE | Datacenter Manager |
|------------|-------------|-------------|
| Inclus avec Proxmox VE | ✅ Oui | ❌ Non |
| Gestion d'un cluster | ✅ Oui | ✅ Oui |
| Gestion de plusieurs clusters | ❌ Non | ✅ Oui |
| Tableau de bord centralisé | ⚠️ Limité | ✅ Oui |
| Vue globale de l'inventaire | ❌ Non | ✅ Oui |
| Surveillance multi-clusters | ❌ Non | ✅ Oui |
| Administration multi-sites | ❌ Non | ✅ Oui |
| Gestion centralisée du parc | ❌ Non | ✅ Oui |
| Interface unique | ❌ Non | ✅ Oui |

---

# 🏫 Une analogie simple

## Datacenter Proxmox VE

Imaginez qu'il s'agit du bureau administratif d'une seule école.

```text
École A
├── Classe 1
├── Classe 2
└── Classe 3
```

---

## Proxmox Datacenter Manager

Imaginez maintenant le bureau administratif d'une commission scolaire.

```text
Commission scolaire
├── École A
├── École B
├── École C
└── École D
```

Chaque école demeure indépendante, mais toutes peuvent être consultées à partir du même endroit.

---

# 🧪 Exemple pour un laboratoire pédagogique

Supposons que vous possédez :

```text
PVE-LAB1
PVE-LAB2
PVE-LAB3
PVE-LAB4
```

### Sans PDM

```text
https://lab1:8006
https://lab2:8006
https://lab3:8006
https://lab4:8006
```

Vous devez ouvrir quatre interfaces différentes.

---

### Avec PDM

```text
https://pdm.college.local
```

Une seule connexion permet d'avoir accès à :

- 🖥️ Tous les nœuds
- 📦 Toutes les machines virtuelles
- 📊 Les ressources système
- 🚨 Les alertes
- 📝 L'inventaire complet

---

# 🏢 Pourquoi PDM est intéressant pour une organisation multi-sites

Imaginez :

```text
Cluster Sudbury
Cluster Toronto
Cluster Ottawa
Cluster Production
```

Aujourd'hui :

- 4 interfaces Web
- 4 connexions
- 4 tableaux de bord

Avec PDM :

- ✅ Une seule interface
- ✅ Une vue consolidée
- ✅ Une surveillance centralisée
- ✅ Une gestion simplifiée

---

# ❗ Ce que PDM ne remplace pas

Beaucoup de personnes pensent que PDM remplace les clusters.

C'est faux.

Chaque cluster continue d'utiliser :

- Corosync
- Le quorum
- La haute disponibilité (HA)
- Le stockage partagé (si nécessaire)

Exemple :

```text
Cluster A (indépendant)
Cluster B (indépendant)
Cluster C (indépendant)

       ↓

      PDM
```

PDM ne fusionne pas les clusters.

Il fournit simplement une couche d'administration centralisée.

---

# 🎓 Résumé

| Composant | Rôle |
|------------|-------|
| 🏢 Datacenter (PVE) | Point central de configuration d'un serveur ou d'un cluster Proxmox |
| 🖥️ Cluster | Groupe de nœuds Proxmox fonctionnant ensemble |
| 🚀 Proxmox Datacenter Manager (PDM) | Interface centralisée pour administrer plusieurs clusters et serveurs |

---

# 🏁 À retenir

Le **Datacenter** que vous voyez dans Proxmox VE 9.3.1 correspond uniquement à **votre environnement Proxmox actuel**.

**Proxmox Datacenter Manager (PDM)** ajoute une couche supérieure qui permet d'administrer **plusieurs clusters Proxmox indépendants à partir d'une seule interface**, un peu comme **VMware vCenter** pour plusieurs hôtes ESXi.

👉 Pour un petit cluster de **3 nœuds**, le Datacenter intégré à Proxmox VE est généralement suffisant.

👉 Pour un environnement comportant **plusieurs clusters, plusieurs laboratoires ou plusieurs campus**, **PDM devient beaucoup plus intéressant** puisqu'il offre une véritable vue centralisée de l'infrastructure.

# 📚 References

[Proxmox Datacenter Manager 1.2 Is Here. Can It Now Be Your Main Proxmox Interface?](https://www.virtualizationhowto.com/2026/12/proxmox-datacenter-manager-1-2-is-here-can-it-now-be-your-main-proxmox-interface/)
