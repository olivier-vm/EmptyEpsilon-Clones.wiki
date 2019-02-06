# on Olivier's MacBook

```
cd /Users/olivier/emptyepsilon
rm -rf EmptyEpsilon-Clones
rm -rf SeriousProton
cp -pr ../github/EmptyEpsilon-Clones .
cp -pr ../github/SeriousProton .
cd EmptyEpsilon-Clones/
git checkout variant/garou
cmake CMakeLists.txt -DSERIOUS_PROTON_DIR=../SeriousProton/
make -j > /Users/olivier/emptyepsilon/compile.log
make -j install >> /Users/olivier/emptyepsilon/compile.log

EmptyEpsilon.app/Contents/MacOS/EmptyEpsilon
```