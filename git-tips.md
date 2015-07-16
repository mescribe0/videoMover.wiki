# submodul
## Ajout
    git submodule add https://github.com/mescribe0/lib.git lib
    
##Récupérer un dépôt avec submodule

    git clone --recursive https://github.com/mescribe0/videoMover.git

ou

    git clone https://github.com/mescribe0/videoMover.git
    cd videoMover

    git submodule init
    git submodule update
    # ou
    git submodule update --init

## Intégrer mise à jour d'un submodule
    cd videoMover/lib
    git fetch
    git log --oneline origin/master -10
    git checkout -q <id>

    cd ..
    git status
    git diff
    git diff --submodule=log
    git commit -am "Mise à jour du submodule <id>"
    git push

## Récupérer dans une rep.
    git pull
    git status
    git submodule update