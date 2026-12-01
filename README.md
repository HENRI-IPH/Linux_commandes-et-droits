# Linux_commandes et droits

## Description
Ce projet nous aide à parcourir un labyrinthe en utilisant quelques commandes linux comme cd, ls et autres.

-------------------------------------------------------------------------------------------------------
 ## 🏰 Le Royaume des Commandes Linux
-------------------------------------------------------------------------------------------------------
## 📖 Le scénario
-------------------------------------------------------------------------------------------------------
Bienvenue dans le royaume de **World**. Depuis plusieurs nuits, un étrange désordre règne au château : des portes autrefois ouvertes sont désormais verrouillées, des manuscrits ont disparu et les passages du donjon sont devenus inaccessibles.

Le grand enchanteur **Merlin** soupçonne qu'un sortilège a bouleversé les **permissions du royaume**. Il a besoin d'un nouvel apprenti pour retrouver les documents perdus, comprendre les protections mises en place et rétablir l'ordre.

Cet apprenti, **c'est vous**.

Mais ici, aucune épée ni baguette magique : votre seul outil est **le terminal Linux**. Chaque salle est un répertoire, chaque parchemin peut être un fichier, et chaque porte fermée représente un défi à résoudre grâce aux commandes et aux droits d'accès.

Votre mission : explorer le royaume, réunir les indices de Merlin et atteindre le sommet du donjon pour lever le sortilège.

## 🗺️ La carte du royaume

```text
World/
├── Chateau/
│   ├── Batiment_principal/
│   │   ├── Bibliotheque/
│   │   │   ├── Bureau_de_Merlin/
│   │   │   │   └── Tiroir/
│   │   │   ├── Latin_et_autres_langues/
│   │   │   └── Mathematiques_pour_debutants/
│   │   └── Salle_du_trone/
│   ├── Cave/
│   ├── Donjon/
│   │   ├── Premier_etage/
│   │   ├── Deuxieme_etage/
│   │   └── Haut_donjon/
│   ├── Entree/
│   ├── Observatoire/
│   └── merlin/
├── Echoppe/
├── Foret/
└── Montagne/
    └── Grotte/
```

-------------------------------------------------------------------------------------------------------
🧩 Séquence 1 : Créer votre dépôt à partir du modèle
-------------------------------------------------------------------------------------------------------
Objectif : obtenir votre propre copie de l'atelier sur GitHub.
-------------------------------------------------------------------------------------------------------

Ce dépôt est un **modèle** (*template*). Vous allez créer **votre propre dépôt** à partir de lui :

1. Connectez-vous à votre compte GitHub (créez-en un gratuitement si besoin sur https://github.com).
2. En haut de cette page, cliquez sur le bouton vert **Use this template** → **Create a new repository**.
3. Choisissez :
   * **Owner** : votre compte ;
   * **Repository name** : par exemple `commandes linux et autres` ;
   * Visibilité : **Public** (ou *Private* si votre enseignant le demande).
4. Cliquez sur **Create repository**.

✅ Vous êtes maintenant sur **votre** dépôt (son adresse contient votre nom d'utilisateur).
Toutes les séquences suivantes se font **depuis votre dépôt**, pas depuis le modèle.

> 💡 *Pourquoi un template plutôt qu'un fork ?* Votre dépôt est indépendant : il n'est pas relié au
> modèle, ses GitHub Actions sont actives d'emblée et votre travail reste bien séparé de celui des autres.

-------------------------------------------------------------------------------------------------------
🧩 Séquence 2 : Ouvrir votre laboratoire dans Codespaces
-------------------------------------------------------------------------------------------------------
Objectif : lancer l'ordinateur en ligne dans lequel vous ferez les exercices.
-------------------------------------------------------------------------------------------------------

1. Sur **votre** dépôt, cliquez sur le bouton vert **Code** → onglet **Codespaces** →
   **Create codespace on main**.
2. Un éditeur (Visual Studio Code) s'ouvre dans votre navigateur. **Lors de la toute première ouverture,
   patientez 3 à 5 minutes** : Docker s'installe et le mini-réseau se construit automatiquement
   (vous pouvez suivre l'avancement dans le terminal en bas).
3. Quand c'est terminé, réalisez les **exercices** pour faire un bilan d vos compétences, démarrer le lab et entrer dans les machines.

> 💡 Pour **retrouver** votre Codespace plus tard : bouton **Code** → **Codespaces** → cliquez sur son nom.
> Pensez à l'**arrêter** quand vous avez fini (menu ☰ en haut à gauche → *Codespaces: Stop Current Codespace*) :
> votre quota gratuit mensuel est limité.

---------------------------------------------------------------------------------------------------
🧩 Séquence 3 : Lancer GameShell et jouer avec les commandes Linux
---------------------------------------------------------------------------------------------------
Objectif : démarrer le jeu GameShell dans un conteneur Ubuntu et réaliser vos premières missions.
---------------------------------------------------------------------------------------------------
Vous allez lancer un **conteneur Ubuntu** dans votre Codespace, y installer le jeu **GameShell**, puis le démarrer.
Chaque ligne ci-dessous se tape dans le **terminal** de votre Codespace, **dans l'ordre**, en attendant la fin de chaque commande avant de passer à la suivante.

1. **Ouvrir un conteneur Ubuntu** (un mini-ordinateur Linux isolé) :
```bash
docker container run -ti ubuntu:18.04 bash
```
 
   ✅ Votre invite de commande change : vous êtes maintenant **dans** le conteneur (vous êtes `root`).
   

2. **Installer les outils nécessaires** (attendre la fin, c'est un peu long) :
```bash
apt-get update && apt-get install -y psmisc nano tree xdotool xinput ldap-utils wget bsdmainutils gcc git python3
```

3. **Télécharger GameShell** et entrer dans son dossier :
```bash
git clone https://github.com/bstocker/gameshell.git && cd gameshell
```

4. **Décompresser l'archive** du jeu :
```bash
tar -xvf GameShell.tgz
```
5. **Désactiver la vérification de la mission 17** (elle ne fonctionne pas dans ce laboratoire) :
```bash
echo "true" > ./GameShell/missions/17_bg/check.sh
```
 
6. **Démarrer le jeu** :
```bash
./GameShell/start.sh
```
 
   ✅ Le message d'accueil de GameShell s'affiche : vous pouvez commencer les missions.
   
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

   
