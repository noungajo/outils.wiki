# accès du serveur d'intégration

> avec chrome/firefox

```bash
    http://192.168.100.31/
```
## liste des comptes

- vilmar
- marc
- arlegil
- jonathan

> tous les login ont le même mot de pass, vous pouvez changer le mot de pass une fois connecté
> Jonathan va vous transmettre le mot de passe
> pour toutes les commandes ci-dessous, à la demande d'un login/mot de passe metter le votre

## List des projets

1. http://jupyter/scopion/blacksport.git
2. http://jupyter/scopion/candf.git
3. http://jupyter/scopion/journalsca.git
4. http://jupyter/scopion/kart.git

# Travail à faire dans la console ubuntu

## modifier le fichier hosts

> on configure le nom du serveur

```bash
$  sudo su
#  echo "192.168.100.31   jupyter" >> /etc/hosts
#  exit
```


## Mon premier commit

```bash
    $ git clone http://jupyter/scopion/<mon_projet>.git
    $ git fetch origin develop
    $ git branch develop
    $ git checkout develop

    STOP ICI
    ...
    ajout des fichiers dans le repertoire cloné (copier/coller)
    ...

    ENSUITE

    $ git add .
    $ git status
    $ git commit -m "first commit"
    $ git push --set-upstream origin develop
```

## Mon deuxième commit et autres

> après ajout des nouveaux fichiers ou modifications

```bash
    $ git add .
    $ git commit -m "mon message important"
    $ git push
```

## créer une nouvelle brancher pour un nouveau module ou une nouvelle fonctionnalité

> une nouvelle branch permet de démarrer une nouvelle fonctionnalité ou modification

```bash
   $ git checkout -b new_module
```
> une fois les dev terminés fusionner avec develop

```bash
  $ git add .
  $ git commit -m "mon super message de commit"
  $ git checkout develop
  $ git merge new_module
```
> on push la mise à jour

```bash
    $ git push
```

## supprimer une branche locale quand on a fini les devs sur la branche

> on peut supprimer la branch si on veut

```bash
    $ git branch -d new_module
```