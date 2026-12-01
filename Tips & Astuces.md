---------------------------------------------------------------------------------------------------
## Tips & Astuces : Docker et Linux
---------------------------------------------------------------------------------------------------
Ce guide rassemble les commandes utiles pour démarrer, relancer et dépanner l'environnement Linux du projet **Linux_commandes-et-droits**.
---------------------------------------------------------------------------------------------------
## 🐳 1. Gérer son conteneur Docker

| Commande | Description |
|---|---|
| `docker ps` | Afficher les conteneurs en cours d'exécution. |
| `docker ps -a` | Afficher tous les conteneurs, y compris ceux arrêtés. |
| `docker start festive_borg` | Démarrer le conteneur existant. |
| `docker stop festive_borg` | Arrêter le conteneur. |
| `docker restart festive_borg` | Redémarrer le conteneur. |
| `docker exec -it festive_borg /bin/bash` | Ouvrir un terminal Bash dans le conteneur en cours d'exécution. |
| `docker logs festive_borg` | Consulter les journaux du conteneur. |
| `docker inspect festive_borg` | Afficher les détails du conteneur. |

### 🚀 Relancer et entrer dans le conteneur

Depuis le **terminal hôte** :

```bash
docker start festive_borg && docker exec -it festive_borg /bin/bash
```

Si le conteneur s'arrête aussitôt, consultez ses journaux :

```bash
docker logs festive_borg
```

## 📂 2. Se déplacer dans Linux

| Commande | Description |
|---|---|
| `pwd` | Afficher le répertoire courant. |
| `ls` | Lister les fichiers et dossiers. |
| `ls -la` | Afficher aussi les éléments cachés et les permissions. |
| `cd /` | Aller à la racine du système. |
| `cd ..` | Remonter au dossier parent. |
| `cd ~` | Aller au répertoire personnel. |
| `tree` | Afficher une arborescence (si installé). |
| `clear` | Effacer l'affichage du terminal. |

### 💡 Retrouver le dossier du jeu

Dans le conteneur :

```bash
find / -type d -name "World" 2>/dev/null
```

`2>/dev/null` masque les messages d'erreur, notamment ceux liés aux accès refusés.

## 🔎 3. Retrouver un script introuvable

**Erreur :**

```text
bash: ./GameShell/start.sh: No such file or directory
```

**Vérifications :**

```bash
pwd
ls -la /
find / -name "start.sh" 2>/dev/null
```

Si le fichier existe réellement dans `/gameshell` :

```bash
cd /gameshell
bash start.sh
```

> Linux distingue les majuscules et les minuscules : `GameShell` et `gameshell` sont différents.

## 🛠️ 4. Résoudre les erreurs fréquentes

### ❌ `command not found`

Exemple :

```text
bash: docker: command not found
```

Cela peut signifier que la commande n'est pas installée, qu'elle est mal orthographiée ou que vous l'exécutez dans le mauvais environnement.

```bash
command -v docker
whoami
hostname
pwd
```

Si vous êtes dans le conteneur et souhaitez utiliser Docker sur l'hôte, quittez la session :

```bash
exit
```

### ❌ `destination path already exists`

Exemple :

```text
fatal: destination path 'gameshell' already exists and is not an empty directory.
```

Le dossier existe déjà. **Ne le supprimez pas sans inspection.**

```bash
ls -la /gameshell
cd /gameshell
git status
```

`git status` fonctionne si le dossier est un dépôt Git.

### ❌ Archive absente

Si `tar -xvf GameShell.tgz` échoue avec `Cannot open`, vérifiez d'abord l'existence de l'archive :

```bash
pwd
ls -lh GameShell.tgz
```

N'exécutez pas une extraction sur un fichier qui n'existe pas.

## 🔐 5. Vérifier les permissions Linux

| Commande | Description |
|---|---|
| `whoami` | Afficher l'utilisateur courant. |
| `id` | Afficher l'identifiant utilisateur et ses groupes. |
| `groups` | Afficher les groupes de l'utilisateur. |
| `ls -l` | Consulter les droits d'accès. |
| `chmod +x script.sh` | Ajouter le droit d'exécution. |
| `chmod 755 script.sh` | Donner `rwx` au propriétaire et `r-x` aux autres. |
| `chown utilisateur fichier` | Changer le propriétaire, avec les privilèges requis. |

### 💡 En cas de `Permission denied`

```bash
ls -l start.sh
chmod +x start.sh
./start.sh
```

N'utilisez `chmod` que sur les fichiers que vous êtes autorisé à modifier. Vous pouvez aussi lancer un script Bash lisible avec `bash start.sh`, sans lui ajouter le droit d'exécution.

## 📦 6. Installer les outils utiles

Dans un conteneur Ubuntu avec `apt-get` et les privilèges nécessaires :

```bash
apt-get update
apt-get install -y nano tree git wget python3
```

Vérifier les versions :

```bash
git --version
python3 --version
```

Si un outil est déjà installé, il n'est pas nécessaire de le réinstaller.

## 🧰 7. Commandes de secours

Dans le conteneur :

```bash
# Identifier l'utilisateur
whoami

# Vérifier le dossier courant
pwd

# Examiner les fichiers et permissions
ls -la

# Retrouver l'arborescence du jeu
find / -type d -name "World" 2>/dev/null

# Retrouver un script de démarrage
find / -name "start.sh" 2>/dev/null

# Consulter les permissions
ls -l

# Quitter la session du conteneur
exit
```

## ⭐ 8. Bonnes pratiques

- ✅ Vérifier son emplacement avec `pwd` avant d'agir.
- ✅ Inspecter un dossier avec `ls -la` avant de le modifier ou supprimer.
- ✅ Vérifier `docker ps -a` avant de créer un nouveau conteneur.
- ✅ Utiliser `docker start` pour reprendre un conteneur existant.
- ✅ Respecter les majuscules et minuscules des chemins.
- ✅ Contrôler les droits avant de lancer un script.
- ✅ Éviter `rm -rf` sans connaître les conséquences.
- ✅ Stocker les données importantes dans un volume Docker ou un dossier monté depuis l'hôte.

## 🎯 À retenir : les trois commandes essentielles

Depuis le terminal hôte :

```bash
# 1. Voir tous les conteneurs
docker ps -a

# 2. Démarrer le conteneur existant
docker start festive_borg

# 3. Entrer dans le conteneur actif
docker exec -it festive_borg /bin/bash
```

Ces commandes permettent de reprendre une session sans recréer un conteneur. Si le conteneur s'arrête immédiatement, inspectez `docker logs festive_borg` avant de continuer.

   

