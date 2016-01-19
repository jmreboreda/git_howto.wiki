# Welcome to the git_howto wiki!

## Primeros pasos

1. Clónate este repo

    ```
    git clone https://github.com/jmreboreda/git_howto
    cd git_howto
    ``` 
1. Crea una rama

    ```
    git branch features/my_first_branch
    ```
1. Cámbiate a ella

    ```
    git checkout features/my_first_branch
    ```
1. Añade cosas

    ```
    echo new_file.txt > my amazing new file!
    git add new_file.txt
    ```
1. Comprueba el estado de tu rama

   ```
   git status
   ```
1. Commitea tus cambios

    ```
    git commit -m "Commiting a new file"
    ``` 
1. Pushea tu rama

    ```
    push -u origin features/my_first_branch
    ```
    **NOTA:** En este paso te pedirá que has login en tu cuenta de github
1. Haz pull-request y acéptalo desde la web
1. Vuelvo a cambiarte a master

    ```
    git checkout master
    ```
1. Haz pull de los cambios

    ```
    git pull
    ```

## Sigue jugando!

1. Crea otra rama

    ```
    git branch features/my_second_branch
    git checkout features/my_second_branch
    ```
1. Edita el archivo

    **NOTA:** Si vas a cambiar de nombre el archivo, eliminarlo o lo que sea utiliza comandos git para informar al repo

    ```
    git mv new_file.txt old_file.txt
    ``` 
    ```
    git rm new_file.txt
    ``` 

