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

   
