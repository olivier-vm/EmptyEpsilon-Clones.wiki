# MacOS
## Prérequis
`xcode` doit être installé

remarque: après une mise à jour de macOS il est impératif de forcer la réinstallation de Command_Line_Tools_for_Xcode_xxxxxxx.dmg. A charger sur le site developer d'Apple ou effacer le répertoire pour permet à `xcode-select` de le réinstaller.

(optionel)
```
sudo rm -rf /Library/Developer/CommandLineTools
```
Installation des command line tools:
```
xcode-select --install
```
Installer le gestionnaire de paquets [Homebrew](http://brew.sh/) afin d'installer certaines dépendances avant de compiler EmptyEpsilon.

Installer `cmake` `ninja` et `sfml` pour compiler le code et les librairies `smfl` dont EmptyEpsilon nécessite.

Et si `git` n'est pas présent, il peut être installé avec `brew`.
```
brew install git cmake sfml ninja
```
## Cloner les repos
Créer un nouveau répertoire `emptyepsilon` où sera rapatrié les sources du jeu, et télécharger `SeriousProton` (game engine) et `EmptyEpsilon-Clones` (le jeu, variante Garou Clones).
```
mkdir -p emptyepsilon && cd emptyepsilon

git clone https://github.com/daid/SeriousProton.git
git clone https://github.com/olivier-vm/EmptyEpsilon-Clones.git
```
## Compilation du jeu
### (Optionel) Pour petite/vieille config, machine avec peu de mémoire vive
Augmenter temporairement certains paramètres du noyau le temps de la compilation. Ces paramètres seront réinitialisés avec le prochain reboot.
```
sysctl -w kern.maxproc=2048
sysctl -w kern.maxprocperuid=1024
```
### Compilation
Aller dans le répertoire `EmptyEpsilon`, forcer l'utilisation de la variante "Clones", et compiler.
```
cd EmptyEpsilon-Clones
git checkout variant/garou

cmake CMakeLists.txt -DSERIOUS_PROTON_DIR=../SeriousProton/
make -j && make -j install
```

## Exécuter le jeu (en mode debug)
Pour ouvrir le jeu en mode debug, exécuter
```
EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon
```
> Remarque: l'application compilée nécessite les paquets Homebrew `sfml` installée localement pour pouvoir fonctionner.
## Installer le jeu
Copier `EmptyEpsilon.app` dans le répertoire `/Applications`
# Microsoft Windows (compilation sous Linux)
Pour compiler une version Microsoft Windows du jeu, la méthode décrite tourne sous Linux Debian 10.
## Prérequis
Debian 10 standard
Les packages nécessaires sont dans le script de compilation.

"git" doit être installé au préalable pour pouvoir cloner les repos et les scripts...
```
sudo apt install git
```
## Cloner les repos
Dans votre répertoire de travail:
```
git clone https://github.com/olivier-vm/EmptyEpsilon-Clones.git
cd EmptyEpsilon-Clones
git checkout variant/garou
cd ..
```
Créer deux liens symboliques pour lancer la compilation
```
ln -s EmptyEpsilon-Clones/build-scripts/build-win.sh build-win.sh
ln -s EmptyEpsilon-Clones/build-scripts/fetch-git-ee.sh fetch-git-ee.sh
```

```
ee@debian-gnu-linux-10-vm:~$ ls -alFh
...
lrwxrwxrwx  1 ee   ee     46 Jul 10 22:02 build-win.sh -> EmptyEpsilon-Clones/build-scripts/build-win.sh*
drwxr-xr-x 16 ee   ee   4.0K Jul 24 13:52 EmptyEpsilon-Clones/
lrwxrwxrwx  1 ee   ee     49 Jul 10 22:23 fetch-git-ee.sh -> EmptyEpsilon-Clones/build-scripts/fetch-git-ee.sh*
drwxr-xr-x  6 ee   ee   4.0K Jul 11 10:57 SeriousProton/
...

```
(remarque: SeriousProton apparaitra lors de la première compilation)
## Usage des scripts
Le script **fetch-git-ee.sh** est uniqument nécessaire pour resynchroniser les repos. Souvent utilisé si on modifie les scripts de build, et qu'on veut pouvoir les resynchroniser en local -> a priori pas nécessaire.

Le script **build-win.sh** est le script à lancer pour démarrer la compilation.
```
ee@debian-gnu-linux-10-vm:~$ ./build-win.sh 
[sudo] password for ee: 
Reading package lists... Done
...
Cloning or updating git repos...
-   Fetching and merging SeriousProton repo at /home/ee/SeriousProton...
Fetching origin
...
-   Fetching and merging EmptyEpsilon repo at /home/ee/EmptyEpsilon-Clones...
Fetching origin
...
Building EmptyEpsilon for Windows...
...
-- Build files have been written to: /home/ee/EmptyEpsilon-Clones/_build_win32
[  1%] Built target script_reference
[ 33%] Built target opus
[100%] Built target EmptyEpsilon
...
Run CPack packaging tool...
CPack: Create package using ZIP
CPack: Install projects
CPack: - Run preinstall target for: EmptyEpsilon
CPack: - Install project: EmptyEpsilon
CPack: Create package
CPack: - package: /home/ee/EmptyEpsilon-Clones/_build_win32/EmptyEpsilon.zip generated.
```
## Installer le jeu
Dézipper, dans le répertoirte désiré pour le jeu, le fichier **EmptyEpsilon-Clones/_build_win32/EmptyEpsilon.zip** qui a été créé à la fin de la compilation.
Le jeu se trouve à la racine, il suffit de démarrer **EmptyEpsilon.exe**