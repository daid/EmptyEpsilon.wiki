# Build from sources

#### Mac

```
brew install cmake sfml

mkdir -p emptyepsilon && cd emptyepsilon

git clone git@github.com:daid/SeriousProton.git
git clone git@github.com:daid/EmptyEpsilon.git

cd EmptyEpsilon

cmake CMakeLists.txt -DSERIOUS_PROTON_DIR:STRING=../SeriousProton/
make && make install

open ./EmptyEpsilon.app
```

#### Linux
TODO


#### Windows
TODO