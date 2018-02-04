# has_and_belongs_to_many #

Dans la leçon précédente on a vu comment utiliser `has_many :through` pour créer des 'associations raccourcies' et pour créer des associations N:N.

Pour les associations N:N on a vu le cas où deux `has_many` vers le même modèle (`Appointment`) donnait une associations N:N entre les deux autres modèles (`Physicians` et `Patient`). Mais ce n'est pas la seule façon de faire.

Dans notes cas précédant, le modèle `Appointment` a son importance dans le data model, par exemple, il permet de connaître la date du RDV. D'où la nécessité d'en faire un modèle à part entière avec des objets instanciés qu'on peut manipuler. 

Mais il se peut qu'on n'ait pas besoin d'accéder au modèle qui défini l'association N:N, par exemple: un prof peut avoir plusieurs classes, une classe peut avoir plusieurs profs, la relation entre les deux, à savoir l'engagement du prof dans une classe, ou l'attribution de la classe au prof, n'a que peut d'importance dans le data modèle, elle n'a pas besoin d'être matérialisé sous forme de modèle.

Rails offre une solution dans ce genre de cas: utiliser `has_and_belongs_to_many`, voyons comment ça marche.

Premièrement on génère les deux modèles qu'on veut associer, sans aucune clé étrangère:


```ruby

rails generate model teacher name:string
rails generate model classroom name:string
```

Ensuite on génère une migration qui crée une table de jonction entre les deux à l'aide de la commande suivante:


```ruby

rails generate migration CreateJoinTableClassroomTeacher classroom teacher
```

La migration sera la suivante:


```ruby

class CreateJoinTableClassroomTeacher < ActiveRecord::Migration[5.1]
  def change
    create_join_table :classrooms, :teachers do |t|
      # t.index [:classroom_id, :teacher_id]
      # t.index [:teacher_id, :classroom_id]
    end
  end
end

```
`classroom_id` et `teacher_id` ne sont pas des clés étrangères, vu que les lignes de la table de jonction `classromms_teachers` n'ont pas d'importance en elles-mêmes, elles sont utilisées uniquement pour mettre en relations des lignes de `classrooms` et de `teachers`.

Maintenant il faut ajouter `has_and_belongs_to_many` aux deux modèles:


```ruby

class Teacher < ApplicationRecord
  has_and_belongs_to_many :classrooms
end
```


```ruby

class Classroom < ApplicationRecord
  has_and_belongs_to_many :teachers
end

```


Voyons un exemple concret en console:


```ruby

2.4.0 :001 > ahmed = Teacher.new name: "Pr. Ahmed"
 => #<Teacher id: nil, name: "Pr. Ahmed", created_at: nil, updated_at: nil> 
2.4.0 :002 > omar = Teacher.new name: "Pr. Omar"
 => #<Teacher id: nil, name: "Pr. Omar", created_at: nil, updated_at: nil> 
2.4.0 :003 > class1 = Classroom.new name: "1S1"
 => #<Classroom id: nil, name: "1S1", created_at: nil, updated_at: nil> 
2.4.0 :004 > class2 = Classroom.new name: "1S2"
 => #<Classroom id: nil, name: "1S2", created_at: nil, updated_at: nil> 
2.4.0 :005 > class1.teachers.any?
 => false 
2.4.0 :006 > class1.teachers << [ ahmed, omar ]
 => #<ActiveRecord::Associations::CollectionProxy [#<Teacher id: nil, name: "Pr. Ahmed", created_at: nil, updated_at: nil>, #<Teacher id: nil, name: "Pr. Omar", created_at: nil, updated_at: nil>]> 
2.4.0 :007 > class2.teachers << [ ahmed, omar ]
 => #<ActiveRecord::Associations::CollectionProxy [#<Teacher id: nil, name: "Pr. Ahmed", created_at: nil, updated_at: nil>, #<Teacher id: nil, name: "Pr. Omar", created_at: nil, updated_at: nil>]> 
2.4.0 :008 > class1.save
   (0.2ms)  begin transaction
  SQL (1.3ms)  INSERT INTO "classrooms" ("name", "created_at", "updated_at") VALUES (?, ?, ?)  [["name", "1S1"], ["created_at", "2017-07-14 09:53:58.339560"], ["updated_at", "2017-07-14 09:53:58.339560"]]
  SQL (0.5ms)  INSERT INTO "teachers" ("name", "created_at", "updated_at") VALUES (?, ?, ?)  [["name", "Pr. Ahmed"], ["created_at", "2017-07-14 09:53:58.345485"], ["updated_at", "2017-07-14 09:53:58.345485"]]
  SQL (0.5ms)  INSERT INTO "classrooms_teachers" ("classroom_id", "teacher_id") VALUES (?, ?)  [["classroom_id", 5], ["teacher_id", 4]]
  SQL (0.1ms)  INSERT INTO "teachers" ("name", "created_at", "updated_at") VALUES (?, ?, ?)  [["name", "Pr. Omar"], ["created_at", "2017-07-14 09:53:58.350554"], ["updated_at", "2017-07-14 09:53:58.350554"]]
  SQL (0.1ms)  INSERT INTO "classrooms_teachers" ("classroom_id", "teacher_id") VALUES (?, ?)  [["classroom_id", 5], ["teacher_id", 5]]
   (1090.7ms)  commit transaction
 => true 
2.4.0 :009 > class2.save
   (0.2ms)  begin transaction
  SQL (1.1ms)  INSERT INTO "classrooms" ("name", "created_at", "updated_at") VALUES (?, ?, ?)  [["name", "1S2"], ["created_at", "2017-07-14 09:54:04.073453"], ["updated_at", "2017-07-14 09:54:04.073453"]]
  SQL (0.1ms)  INSERT INTO "classrooms_teachers" ("classroom_id", "teacher_id") VALUES (?, ?)  [["classroom_id", 6], ["teacher_id", 4]]
  SQL (0.1ms)  INSERT INTO "classrooms_teachers" ("classroom_id", "teacher_id") VALUES (?, ?)  [["classroom_id", 6], ["teacher_id", 5]]
   (141.2ms)  commit transaction
 => true 
2.4.0 :010 > ahmed.reload.classrooms.count
  Teacher Load (0.6ms)  SELECT  "teachers".* FROM "teachers" WHERE "teachers"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
   (0.2ms)  SELECT COUNT(*) FROM "classrooms" INNER JOIN "classrooms_teachers" ON "classrooms"."id" = "classrooms_teachers"."classroom_id" WHERE "classrooms_teachers"."teacher_id" = ?  [["teacher_id", 4]]
 => 2 
2.4.0 :011 > ahmed.reload.classrooms.each { |c| puts " >> " + c.name }
  Teacher Load (0.3ms)  SELECT  "teachers".* FROM "teachers" WHERE "teachers"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
  Classroom Load (0.2ms)  SELECT "classrooms".* FROM "classrooms" INNER JOIN "classrooms_teachers" ON "classrooms"."id" = "classrooms_teachers"."classroom_id" WHERE "classrooms_teachers"."teacher_id" = ?  [["teacher_id", 4]]
 >> 1S1
 >> 1S2
 => [#<Classroom id: 5, name: "1S1", created_at: "2017-07-14 09:53:58", updated_at: "2017-07-14 09:53:58">, #<Classroom id: 6, name: "1S2", created_at: "2017-07-14 09:54:04", updated_at: "2017-07-14 09:54:04">] 
2.4.0 :012 > omar.reload.classrooms.each { |c| puts " >> " + c.name } 
  Teacher Load (0.3ms)  SELECT  "teachers".* FROM "teachers" WHERE "teachers"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
  Classroom Load (0.3ms)  SELECT "classrooms".* FROM "classrooms" INNER JOIN "classrooms_teachers" ON "classrooms"."id" = "classrooms_teachers"."classroom_id" WHERE "classrooms_teachers"."teacher_id" = ?  [["teacher_id", 5]]
 >> 1S1
 >> 1S2
 => [#<Classroom id: 5, name: "1S1", created_at: "2017-07-14 09:53:58", updated_at: "2017-07-14 09:53:58">, #<Classroom id: 6, name: "1S2", created_at: "2017-07-14 09:54:04", updated_at: "2017-07-14 09:54:04">] 
```

### ERD ###

[[https://github.com/ubugnu/RoR/blob/master/imgs/assoc_part5_1.jpg]]