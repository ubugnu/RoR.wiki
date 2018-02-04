# Tester rapidement des snippets avec zeus #

Selon la page de développement de `zeus`, voilà à quoi il sert:

*"Zeus preloads your Rails app so that your normal development tasks such as console, server, generate, and specs/tests take less than one second."*

Car, vous l'avez peut être remarqué, la génération de contrôleurs, le lancement de la console, les tests, tout prennent un certain temps avec `rails`. Zeus rend ces processus possibles en moins d'une seconde, parfait quand on ne veut que tester quelques concepts et/ou bouts de code.

L'installation se fait avec:


```ruby

gem install zeus
```

Après, j'ai créé quelques scripts et alias bash qui permettent de faire des opérations directement, je les mettrais ici au fur et à mesure que j'en conçoive:

### Créer rapidement une application vierge et lancer le serveur `zeus` ###

J'ai créé un script dans `/usr/bin` pour pouvoir l'associer à un raccourci clavier:

```
#!bash
#!/usr/bin/env bash

killall zeus-linux-amd64
cd ~/Dev/my_rails_training
rm -fr app
rails new app --skip-bundle
cd app
bundle exec spring binstub --all
zeus init
tilix -w ~/Dev/my_rails_training/app --full-screen &
zeus start
```

Si vous avez (on ne sait jamais!) une machine/système 32 bits, replacer la première ligne par:


```
#!bash
killall zeus
```
L'avant-dernière ligne ne fait que lancer une session de terminal `tilix`, vous pouvez normalement juste le remplacer par `gnome-terminal` si c'est celui ci que vous possédez, sinon vous pouvez chercher la commande adéquate pour votre terminal (n'oublier pas le `&` à la fin) ou simplement commenter cette ligne pour ne pas avoir de terminal qui se lance.


### Créer rapidement un model ###
dans `~/.bashrc` rajouter la fonction:

```
#!bash

function rgm() {
  zeus g model "$@" --no-test-framework
  zeus rake db:migrate
}
```
J'ai appelé la fonction `rgm` pour *rails generate model* mais vous pouvez choisir le nom que vous trouvez naturel.

Ensuite au lieu d’exécuter:

```
#!bash

rails generate model Foo col1:string col2:string
rails db:migrate
```

Qui va prendre quelques secondes, on lance:


```
#!bash

rgm Foo col1:string col2:string
```
qui s’exécutera en moins d'une seconde. Bien sûr le serveur `zeus` doit être en marche. Remarquez aussi qu'on a omis les fichiers de test, pensez à enlever `--no-test-framework` si vous voulez tester des "tests".

### Supprimer rapidement des modèles et rétrograder les dernières migrations ###

Si les `n` derniers modèles que vous avez construit ne vous conviennent pas, pas de problème, rajouter cette fonction à `~/.bashrc`:


```
#!bash

function rdm() {
        n_args=$#
        zeus rake db:rollback STEP=$n_args
        for model in "$@"; do zeus d model $model; done;
}

```