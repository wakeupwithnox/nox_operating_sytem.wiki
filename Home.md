

Pour préparer notre futur système d'exploitation pour notre réveil NOX, j'ai une VM LINUX dans mon cas c'est une Ubuntu 14.04 sur laquelle j'ai installé différents paquets :

    sudo apt-get install qemu-user-static debootstrap binfmt-support

La distibution que nous allons préparer est une Debian Jessie.
Créons 2 variables qui nous utiliserons dans ce tuto. Attention si vous quittez ce process il faudra recréer les variables. Ou voulez creer un dossier nox_operating_system.
Dans une console au niveau du dossier nox_operating_system

    targetdir=rootfs_git
    distro=jessie