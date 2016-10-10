CTIGI AUTH eh a plataforma criada por nós onde todos os sistemas utilizam uma base única (human_resources) de usuários.

## Criação do Modelo User

O modelo User utiliza referências advindas da autenticação através do ctigi_auth e do human_resources. Crie uma migration e adicione esses atributos:

```ruby
rails g migration create_user
```

```ruby
  def change
    create_table :users do |t|
      t.string :email, null: false, default: ""
      t.string :first_name
      t.string :last_name
      t.string :avatar_url
      t.boolean  "active", default: true
      t.integer  "ctigi_auth_uid"
      t.string   "ctigi_auth_access_token"
      t.timestamps null: false
      t.timestamps
    end
    add_index :users, :email, unique: true
  end
```


```
rake db:migrate
```
## Criação de Métodos de controllers para users
