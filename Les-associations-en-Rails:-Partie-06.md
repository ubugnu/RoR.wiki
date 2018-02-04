# has_one :through #

Tout comme `:through` peut utiliser la transitivité de `has_many` pour créer des méthodes raccourcies, `has_one` peut aussi être combinée à `:through` pour créer des méthodes raccourcies. Mais il est clair qu'elle ne peut être utilisée pour définir des associations N:N.

Supposons que dans un réseau social, chaque utilisateur n'a qu'un compte, et chaque compte n'est définie que par un seul avatar, donc chaque utilisateur n'a qu'un seul avatar.

D'abord, créons les modèles:


```ruby

rails generate user first_name:string last_name:string date_of_birth:date
rails generate account email:string password:string user:belongs_to
rails generate avatar url:string account:belongs_to
```

Ensuite ajoutons les `has_one` et `has_one :through`:


```ruby

class User < ApplicationRecord
  has_one :account
  has_one :avatar, through: :account
end

```


```ruby

class Account < ApplicationRecord
  belongs_to :user
  has_one :avatar
end
```

Et testons en console:


```ruby

2.4.0 :001 > user = User.new first_name: "ubu", last_name: "gnu", date_of_birth: 32.years.ago                            
 => #<User id: nil, first_name: "ubu", last_name: "gnu", date_of_birth: "1985-07-14", created_at: nil, updated_at: nil> 
2.4.0 :002 > account = Account.new email: "ubugnu@gmail.com", password: "easy"                                           
 => #<Account id: nil, email: "ubugnu@gmail.com", password: "easy", user_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :003 > avatar = Avatar.new url: "https://www.google.dz/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png"
 => #<Avatar id: nil, url: "https://www.google.dz/images/branding/googlelogo/1...", account_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :004 > account.avatar = avatar
 => #<Avatar id: nil, url: "https://www.google.dz/images/branding/googlelogo/1...", account_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :005 > user.account = account
 => #<Account id: nil, email: "ubugnu@gmail.com", password: "easy", user_id: nil, created_at: nil, updated_at: nil> 
2.4.0 :007 > user.save
   (0.2ms)  begin transaction
  SQL (0.4ms)  INSERT INTO "users" ("first_name", "last_name", "date_of_birth", "created_at", "updated_at") VALUES (?, ?, ?, ?, ?)  [["first_name", "ubu"], ["last_name", "gnu"], ["date_of_birth", "1985-07-14"], ["created_at", "2017-07-14 12:04:07.552796"], ["updated_at", "2017-07-14 12:04:07.552796"]]
  SQL (0.2ms)  INSERT INTO "accounts" ("email", "password", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?, ?)  [["email", "ubugnu@gmail.com"], ["password", "easy"], ["user_id", 2], ["created_at", "2017-07-14 12:04:07.570816"], ["updated_at", "2017-07-14 12:04:07.570816"]]
  SQL (0.2ms)  INSERT INTO "avatars" ("url", "account_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["url", "https://www.google.dz/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png"], ["account_id", 2], ["created_at", "2017-07-14 12:04:07.572108"], ["updated_at", "2017-07-14 12:04:07.572108"]]
   (1447.9ms)  commit transaction
 => true  
2.4.0 :009 > user.reload.avatar.url
  User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Avatar Load (0.1ms)  SELECT  "avatars".* FROM "avatars" INNER JOIN "accounts" ON "avatars"."account_id" = "accounts"."id" WHERE "accounts"."user_id" = ? LIMIT ?  [["user_id", 2], ["LIMIT", 1]]
 => "https://www.google.dz/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png" 
```
### ERD ###

[[https://github.com/ubugnu/RoR/blob/master/imgs/assoc_part6_1.jpg]]