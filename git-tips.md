# submodule
##Récupérer un dépôt

    git clone --recursive https://github.com/mescribe0/videoMover.git

ou

    git clone https://github.com/mescribe0/videoMover.git
    cd videoMover

    git submodule init
    git submodule update
    # ou
    git submodule update --init

## Récupérer une mise à jour
    cd videoMover/lib
    git ftech
    git log --oneline origin/master -10
    git checkout -q <id>

    cd ..
    git status
    git diff
    git diff --submodule=log
    git commit -am "Mise à jour du submodule <id>"
    git push
