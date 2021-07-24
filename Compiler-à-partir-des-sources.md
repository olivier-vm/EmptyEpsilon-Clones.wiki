# MacOS
## Prérequis
xcode doit être installé
```
xcode-select --install
```

Installer le gestionnaire de paquets [Homebrew](http://brew.sh/) afin d'installer certaines dépendances avant de compiler EmptyEpsilon.

Installer `cmake` et `sfml` pour compiler le code et les librairies `smfl` dont EmptyEpsilon nécessite.
Si `git` n'est pas présent, il peut être installé avec `brew`.
```
brew install cmake sfml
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
Les packages nécessaire à installer sont dans le script de compilation.
"git" doit être installé au préalable pour pouvoir cloner les repos et les scripts...
```
sudo apt install git
```
## Cloner les repos
Dans votre répertoire de travail:
```
git clone https://github.com/olivier-vm/EmptyEpsilon-Clones.git
```
Créer deux liens symboliques pour lancer la compilation
```
ln -s EmptyEpsilon-Clones/build-scripts/build-win.sh build-win.sh
ln -s EmptyEpsilon-Clones/build-scripts/fetch-git-ee.sh fetch-git-ee.sh
```

```
ee@debian-gnu-linux-10-vm:~$ ls -alFh
total 100K
drwxr-xr-x 19 ee   ee   4.0K Jul 24 16:46 ./
drwxr-xr-x  3 root root 4.0K Jul 10 17:24 ../
-rw-------  1 ee   ee   1.9K Jul 24 13:57 .bash_history
-rw-r--r--  1 ee   ee    220 Jul 10 17:20 .bash_logout
-rw-r--r--  1 ee   ee   3.5K Jul 10 17:20 .bashrc
lrwxrwxrwx  1 ee   ee     46 Jul 10 22:02 build-win.sh -> EmptyEpsilon-Clones/build-scripts/build-win.sh*
drwx------ 12 ee   ee   4.0K Jul 11 10:50 .cache/
drwx------ 10 ee   ee   4.0K Jul 24 16:46 .config/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:37 Desktop/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Documents/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Downloads/
drwxr-xr-x 16 ee   ee   4.0K Jul 24 13:52 EmptyEpsilon-Clones/
lrwxrwxrwx  1 ee   ee     49 Jul 10 22:23 fetch-git-ee.sh -> EmptyEpsilon-Clones/build-scripts/fetch-git-ee.sh*
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:43 fontconfig/
drwx------  3 ee   ee   4.0K Jul 10 17:39 .gnupg/
-rw-------  1 ee   ee   4.9K Jul 24 16:46 .ICEauthority
drwxr-xr-x  3 ee   ee   4.0K Jul 10 17:22 .local/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Music/
drwxr-xr-x  2 ee   ee   4.0K Jul 24 16:46 .parallels/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Pictures/
-rw-r--r--  1 ee   ee    807 Jul 10 17:20 .profile
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Public/
drwxr-xr-x  6 ee   ee   4.0K Jul 11 10:57 SeriousProton/
drwx------  2 ee   ee   4.0K Jul 10 17:39 .ssh/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Templates/
drwxr-xr-x  2 ee   ee   4.0K Jul 10 17:22 Videos/
```
## Usage des scripts
Le script **fetch-git-ee.sh** est uniqument nécessaire pour resynchroniser les repos. Souvent utiliser si on mopdifie les scripts de build, et qu'on veut pouvoir les resynchoniser en local -> a priori pas nécessaire
Le script **build-win.sh** est le script à lancer pour démarrer la compilation.
```
ee@debian-gnu-linux-10-vm:~$ ./build-win.sh 
[sudo] password for ee: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
build-essential is already the newest version (12.6).
cmake is already the newest version (3.13.4-1).
git is already the newest version (1:2.20.1-2+deb10u3).
mingw-w64 is already the newest version (6.0.0-3).
ninja-build is already the newest version (1.8.2-1).
zip is already the newest version (3.0-11+b1).
0 upgraded, 0 newly installed, 0 to remove and 15 not upgraded.
Cloning or updating git repos...
-   Fetching and merging SeriousProton repo at /home/ee/SeriousProton...
Fetching origin
fatal: No current branch.

-   Fetching and merging EmptyEpsilon repo at /home/ee/EmptyEpsilon-Clones...
Fetching origin
Already up to date.

HEAD is now at e4b86f2 Add a function to the windowmanager to set the window title.
Already on 'variant/garou'
Your branch is up to date with 'origin/variant/garou'.
Building EmptyEpsilon for Windows...
-- ENABLE_CRASH_LOGGER is ON
CMake Warning (dev) at CMakeLists.txt:394 (find_package):
  Policy CMP0074 is not set: find_package uses <PackageName>_ROOT variables.
  Run "cmake --help-policy CMP0074" for policy details.  Use the cmake_policy
  command to set the policy and suppress this warning.

  CMake variable SFML_ROOT is set to:

    /home/ee/EmptyEpsilon-Clones/cmake/_win32//sysroot/

  For compatibility, CMake is ignoring the variable.
This warning is for project developers.  Use -Wno-dev to suppress it.

-- Found SFML 2.5.1 in /home/ee/EmptyEpsilon-Clones/cmake/_win32/sysroot/include
-- Configuring done
-- Generating done
-- Build files have been written to: /home/ee/EmptyEpsilon-Clones/_build_win32
[  1%] Built target script_reference
[ 33%] Built target opus
[100%] Built target EmptyEpsilon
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