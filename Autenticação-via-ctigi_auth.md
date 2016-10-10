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

Métodos responsáveis pelo repasse da autenticação. Crie dois arquivos dentro de app/controllers/users:

**omniauth_callbacks_controller.rb**

```ruby
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  def after_omniauth_failure_path_for(*)
    root_path
  end

  def ctigi_auth
    begin
      oauth_data = request.env["omniauth.auth"]
      @user = User.find_or_create_for_ctigi_auth_oauth(oauth_data)
      if @user.persisted?
        sign_in_and_redirect @user, event: :authentication #this will throw if @user is not activated
      else
        redirect_to root_path
      end
    rescue
      redirect_to root_path
    end
  end
end
```

**sessions_controller.rb**

```ruby
class Users::SessionsController < Devise::SessionsController
  def destroy
    super

    flash.delete :notice
    cookies.clear(domain: :all)
  end
end
```