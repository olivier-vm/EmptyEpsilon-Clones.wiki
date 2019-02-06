# MacOS
## Prérequis
xcode doit être installé
```
xcode-select --install
```

Installer le gestionnaire de paquets [Homebrew](http://brew.sh/) afin d'installer certaines dépendances avant de compiler EmptyEpsilon.

Installer `cmake` et SFML pour compiler le code et la dépendance `smfl` dont EmptyEpsilon nécessite.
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

> Remarque: l'application compilée nécessite les paquets Homebrew `cmake` et `sfml` installée localement pour pouvoir fonctionner.

## Installer le jeu
Copier `EmptyEpsilon.app` dans le répertoire `/Applications`