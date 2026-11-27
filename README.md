# m2chps-mpi41

Image Docker légère basée sur Debian Trixie pour des simulations HPC avec OpenMPI 4.1 et mpi4py.

L’image est conçue pour être utilisée **sans privilèges root** pour le démon SSH (sshd tourne en tant que `mpiuser`). Elle est destinée à constituer un petit cluster MPI (un nœud head + un ou plusieurs nœuds compute) via Docker Compose / Swarm.

## Contenu de l’image

- Debian Trixie Slim
- OpenMPI 4.1.8 (compilé et installé dans `/usr/local`)
- Python 3 + environnement virtuel dans `/opt/venv`
- `mpi4py` installé dans le venv
- Utilisateur `mpiuser` (uid 1000) avec droits sudo sans mot de passe
- SSH configuré pour permettre la communication inter-nœuds MPI (clés via Docker secrets)
- Tini comme PID 1
- Dossier partagé `/usr/local/var/mpishare`

## Prérequis

- Docker et Docker Compose (v2+)
- Un réseau overlay Docker (pour le mode Swarm ou multi-hôtes)

## Construction de l’image

```bash
docker build -t jmbatto/m2chps-mpi41:latest .
```

## Préparation des clés SSH

Créez un répertoire `ssh/` à la racine du projet et placez-y les fichiers suivants :

```bash
mkdir -p ssh
ssh-keygen -t ed25519 -f ssh/id_rsa.mpi -N ""
cp ssh/id_rsa.mpi.pub ssh/authorized_keys   # ou générez un authorized_keys adapté
```

Fichiers attendus par le `docker-compose.yml` :

- `ssh/id_rsa.mpi` (clé privée)
- `ssh/id_rsa.mpi.pub` (clé publique)
- `ssh/id_rsa.mpi.pub` (utilisé aussi comme `authorized_keys`)

## Démarrage du cluster

Le `docker-compose.yml` attend un réseau overlay nommé `yml_mpinet`.

```bash
# Création du réseau overlay (une seule fois)
docker network create --driver=overlay --attachable yml_mpinet

# Démarrage
docker compose up -d
```

Services :

- `mpihead` : nœud head (expose le port 22)
- `mpinode` : nœud compute

Les deux services montent le même volume sur `/usr/local/var/mpishare` et reçoivent les clés SSH via Docker secrets.

## Utilisation

Une fois les conteneurs démarrés, vous pouvez vous connecter au nœud head :

```bash
docker compose exec mpihead bash
# ou via SSH si vous avez publié le port
```

Exemple de lancement d’un job MPI (depuis le nœud head) :

```bash
# Avec mpi4py
mpirun -n 4 python3 /home/mpiuser/mpi4py_benchmarks/votre_script.py

# Ou avec un binaire compilé avec mpicc
mpirun -n 2 --host mpihead,mpinode votre_binaire
```

Le dossier `/usr/local/var/mpishare` est partagé entre les nœuds (utile pour des fichiers d’entrée/sortie ou des scripts).

## Notes de sécurité

Cette image est pensée pour un **environnement contrôlé / de simulation** :

- Authentification par mot de passe vide activée (`PermitEmptyPasswords yes`)
- `mpiuser` dispose de sudo sans mot de passe
- Vérification stricte des host keys désactivée

Ne l’exposez pas sur Internet sans durcissement supplémentaire (clés uniquement, mot de passe fort, restriction réseau, etc.).

## Structure des fichiers importants

| Chemin | Rôle |
|--------|------|
| `/home/mpiuser/.ssh-source/` | Clés injectées via Docker secrets (copiées au démarrage) |
| `/home/mpiuser/ssh/` | Configuration et clés d’hôte de sshd |
| `/usr/local/var/mpishare` | Volume partagé entre les nœuds |
| `/opt/venv` | Environnement Python avec mpi4py |

## Avertissements

- L’image utilise OpenMPI 4.1.8 et Python 3.13 (Debian Trixie).
- Les clés DSA ne sont plus supportées par OpenSSH de Trixie (seules RSA, ECDSA et Ed25519 sont générées).
- Le `CMD` est en forme shell (warning Docker non bloquant grâce à Tini).

## Licence / Maintainer

Maintainer : jmbatto  
Usage interne / recherche / simulation HPC.

