# belongs_to #

## Qu'est ce que c'est? ##

La méthode `belongs_to` permet de dire que chaque instance du modèle dans lequel elle a été appelée appartient à une instance d'un autre modèle (ce dernier sera passé en argument à la méthode comme symbole).

## Comment l'utiliser? ##

Il suffit de passer en argument le nom du modèle associé, avec pour type `belongs_to` lors de la génération du modèle. Par exemple si on veut dire que chaque livre devra appartenir à un auteur on devra faire:

```
#!ruby
rails generate model author
rails generate model book author:belongs_to
```
où `Author` est le modèle décrivant les auteurs. Ceci va créer la migration suivante:

```
#!ruby

class CreateBooks < ActiveRecord::Migration[5.1]
  def change
    create_table :books do |t|
      t.belongs_to :author, foreign_key: true

      t.timestamps
    end
  end
end

```
Ce qui donnera la transaction SQL suivante:

```
#!sql

BEGIN TRANSACTION;
CREATE TABLE "books" (
        "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, 
        "author_id" integer, 
        "created_at" datetime NOT NULL, 
        "updated_at" datetime NOT NULL, 
        CONSTRAINT "fk_rails_53d51ce16a" FOREIGN KEY ("author_id") REFERENCES "authors" ("id")
);
CREATE TABLE "authors" (
        "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, 
        "created_at" datetime NOT NULL, 
        "updated_at" datetime NOT NULL
);
CREATE INDEX "index_books_on_author_id" ON "books" ("author_id");
COMMIT;
```
On voit qu'une colonne `author_id` a été créée et qu'elle fait référence à la colonne `id` de la table **Authors**. Par la même occasion, Rails a fait en sorte qu'elle soit indexée.

Aussi, les deux modèles seront définis par les classes suivantes:

```
#!ruby

class Author < ApplicationRecord
end
```

```
#!ruby

class Book < ApplicationRecord
  belongs_to :author
end
```
On voit qu'on n'a pas besoin d'ajouter l'appel à la méthode `belongs_to`, rails l'a ajouté automatiquement lors de la génération du modèle (en se basant sur `author:belongs_to`)

## Quelle sorte de relation a été créée? ##
C'est une association N:1, c'est à dire que chaque livre doit avoir obligatoirement un seul et unique auteur, et que rien n'empêche qu'un auteur ait plusieurs livres. La preuve en console:

```
#!ruby

2.4.0 :001 > ahmed = Author.new
 => #<Author id: nil, created_at: nil, updated_at: nil> 
2.4.0 :002 > omar = Author.new
 => #<Author id: nil, created_at: nil, updated_at: nil> 
2.4.0 :003 > quantum_intro = Book.new
 => #<Book id: nil, author_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :004 > algebra_intro = Book.new
 => #<Book id: nil, author_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :005 > ahmed.valid?
 => true 
2.4.0 :006 > quantum_intro.valid?
 => false 
2.4.0 :007 > quantum_intro.errors.messages
 => {:author=>["must exist"]} 
2.4.0 :008 > quantum_intro.author
 => nil 
2.4.0 :009 > quantum_intro.author = ahmed
 => #<Author id: nil, created_at: nil, updated_at: nil> 
2.4.0 :010 > quantum_intro.valid?         
 => true 
2.4.0 :011 > quantum_intro.author        
 => #<Author id: nil, created_at: nil, updated_at: nil> 
2.4.0 :012 > quantum_intro.save
   (0.2ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "authors" ("created_at", "updated_at") VALUES (?, ?)  [["created_at", "2017-07-12 13:11:10.644053"], ["updated_at", "2017-07-12 13:11:10.644053"]]
  SQL (0.2ms)  INSERT INTO "books" ("author_id", "created_at", "updated_at") VALUES (?, ?, ?)  [["author_id", 1], ["created_at", "2017-07-12 13:11:10.661759"], ["updated_at", "2017-07-12 13:11:10.661759"]]
   (111.8ms)  commit transaction
 => true 
2.4.0 :014 > algebra_intro.valid?
 => false 
2.4.0 :015 > algebra_intro.author = ahmed
 => #<Author id: 1, created_at: "2017-07-12 13:11:10", updated_at: "2017-07-12 13:11:10"> 
2.4.0 :016 > algebra_intro.valid?        
 => true 
2.4.0 :017 > algebra_intro.save
   (0.3ms)  begin transaction
  SQL (1.3ms)  INSERT INTO "books" ("author_id", "created_at", "updated_at") VALUES (?, ?, ?)  [["author_id", 1], ["created_at", "2017-07-12 13:12:53.567057"], ["updated_at", "2017-07-12 13:12:53.567057"]]
   (90.5ms)  commit transaction
 => true 
```
Les remarques les plus importantes sont:

* Le livre `quantum_intro` était non valide jusqu'à ce qu'on lui assigne un auteur.
* Le message d'erreur disait que ce livre doit obligatoirement avoir un auteur pour être valide.
* Les instances du modèle `Book` se sont vues dotées des méthodes `.author` et `.author=` qui sont des 'getters' et des 'setters' d'arguments qui permettront de lire/écrire depuis/dans la table associée **Authors** lors de la sauvegarde avec `.save`.
* La sauvegarde du livre enclenche automatiquement avant elle la sauvegarde de l'auteur associé (s'il n'existe pas dans la table)
* L'auteur `ahmed` peut avoir deux livres associés à lui.

Il ne manque plus que de pouvoir avoir les livres d'un auteur à partir de l'objet représentant l'auteur lui-même, pour l'instant c'est impossible à faire directement (via des getters sur `ahmed`). Pour rendre cela possible, il faut d'abord préciser si cette relation est N:1 ou simplement 1:1 (via `has_many` et `has_one`)