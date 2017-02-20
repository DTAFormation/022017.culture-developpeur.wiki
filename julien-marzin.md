# Julien Marzin

![Bender](http://vignette3.wikia.nocookie.net/en.futurama/images/7/70/BenderTheOffender.jpg/revision/latest?cb=20110614181253)

## Bio

Développeur Java de formation, Julien a évolué plus de deux ans en SSII, et s'est formé sur différentes technologies web en parallèle.
Attiré par l’aventure, il a voyagé et travaillé une année en Australie. Il ainsi perfectionné son niveau en anglais.
Aujourd’hui prêt à relever de nouveaux challenges, il souhaite mettre son savoir-faire à disposition d’une entreprise dynamique, dans un cadre évolutif.

## Code

### Mon script dotfiles.sh

    #!/bin/bash
    ############################
    # .make.sh
    # This script creates symlinks from the home directory to any desired dotfiles in ~/dotfiles
    ############################
    
    ########## Variables
    
    dir=~/dotfiles                    # dotfiles directory
    olddir=~/dotfiles_old             # old dotfiles backup directory
    files="vimrc zshrc"    # list of files/folders to symlink in homedir
    
    ##########
    
    # create dotfiles_old in homedir
    echo "Creating $olddir for backup of any existing dotfiles in ~"
    mkdir -p $olddir
    echo "...done"
    
    # change to the dotfiles directory
    echo "Changing to the $dir directory"
    cd $dir
    echo "...done"
    
    # move any existing dotfiles in homedir to dotfiles_old directory, then create symlinks 
    for file in $files; do
        echo "Moving any existing dotfiles from ~ to $olddir"
        mv ~/.$file ~/dotfiles_old/
        echo "Creating symlink to $file in home directory."
        ln -s $dir/$file ~/.$file
    done