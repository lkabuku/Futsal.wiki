**# Création d’un fichier history pour le Git Prompt**

1. Créer le fichier .bash_history

`vim ~/.bash_history`

1. Ecrire les lignes suivantes dans le fichier

_export HISTCONTROL=ignoreboth_

_export HISTSIZE=10000_

_export HISTFILESIZE=20000_

_shopt -s histappend_

_export PROMPT_COMMAND='history -a'_


