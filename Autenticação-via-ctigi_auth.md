CTIGI AUTH eh a plataforma criada por nós onde todos os sistemas utilizam uma base única (human_resources) de usuários.

Adicione ao seu Gemfile:

```ruby
gem 'devise', git: 'https://github.com/plataformatec/devise.git'
gem 'omniauth-oauth2', '~> 1.3.1'
gem 'figaro'
gem 'pundit'
gem 'responders'
```

```
bundle install
```

## Criação do Modelo User

O modelo User utiliza referências advindas da autenticação através do ctigi_auth e do human_resources. Crie uma migration e adicione esses atributos:

```ruby
rails g model user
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

Após Migration, adicionar ao modelo user:

**app/models/user.rb**

```ruby
devise :omniauthable

def self.find_or_create_for_ctigi_auth_oauth(oauth_data)
  user = where(ctigi_auth_uid: oauth_data.uid).first_or_initialize
  user.first_name = oauth_data.info.first_name
  last_name = oauth_data.info.last_name
  user.email = oauth_data.info.email
  user.ctigi_auth_access_token = oauth_data.credentials.token
  user.avatar_url = oauth_data.info.avatar_full_path
  user.save

  return user
end
```

## Criação de Métodos de controllers para users

Métodos responsáveis pelo repasse da autenticação. Crie dois arquivos dentro de app/controllers/users:

**app/controllers/users/omniauth_callbacks_controller.rb**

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

**app/controllers/users/sessions_controller.rb**

```ruby
class Users::SessionsController < Devise::SessionsController
  def destroy
    super

    flash.delete :notice
    cookies.clear(domain: :all)
  end
end
```

**FIQUE ATENTO**, substitua nome_da_app no trecho abaixo pelo nome da sua app

Adicione o diretorio lib para ser lido no up da aplicacao:

vá em **config/application.rb** e adicione:
```
config.autoload_paths << Rails.root.join("lib")
```
**lib/omni_auth/strategies/nome_da_app_auth.rb**

```ruby
require "omniauth-oauth2"

module OmniAuth
  module Strategies
    class NomeDaAppAuth < OmniAuth::Strategies::OAuth2
      option :name, "ctigi_auth"
      option :client_options, {
        site:          Figaro.env.ctigi_auth_app_url,
        authorize_url: "/oauth/authorize"
      }

      option :authorize_params, { layout: "login" }

      uid { raw_info["user"]["nome_da_app_auth_uid"] }

      info do
        {
          email: raw_info["user"]["email"],
          first_name: raw_info['user']['person']['name'],
          last_name: raw_info['user']['person']['last_name'],
          avatar_full_path: raw_info['user']['person']['avatar_full_path']
        }
      end

      extra do
        { raw_info: raw_info }
      end

      def raw_info
        raw_info ||= access_token.get("/api/v1/credentials/me").parsed
      end

      def callback_url
        super
      end
    end
  end
end

```
no terminal digite:
```
rails generate devise:install
```

abra o arquivo **config/initializers/devise.rb** e ache o trecho do código referente ao omniauth:
**FIQUE ATENTO**, substitua nome_da_app no trecho abaixo pelo nome da sua app

Veja que a referência do omniauth em strategy_class é a mesma que criamos acima
```ruby
  # ==> OmniAuth
  config.omniauth :ctigi_auth, Figaro.env.ctigi_auth_app_id, Figaro.env.ctigi_auth_app_secret,
                   client_options: { site: Figaro.env.ctigi_auth_app_url },
                   strategy_class: OmniAuth::Strategies::nome_da_appAuth,
                   authorize_params: { layout: "login_cp" },
                   setup: true
```

gere as chaves da app no ctigi_auth. Guarde-as pois iremos colocá-las em nosso application.yml

ex:
```
Id da Aplicação (Application Id):
86bfe201c8f5a3ad1232bc1f5087b734945ad9c3282ea781aac8eceae3a07077

Segredo (Secret):
a80b9ad1c65fd3758bafe3090059f6907a37fa1c46803f239f2fe910267ae791
```
Verifique se voce possui o arquivo **config/application.yml**, caso nao tenha, utilize o comando 
```
cp config/application.yml.example config/application.yml
```
O application.yml possui diversas variáveis que são utilizadas pela app.

coloque:
```
ctigi_auth_app_id: Id da Aplicação
ctigi_auth_app_secret: Segredo (Secret)
```
ou seja, seguindo o exemplo acima:
```
ctigi_auth_app_id: 86bfe201c8f5a3ad1232bc1f5087b734945ad9c3282ea781aac8eceae3a07077
ctigi_auth_app_secret: a80b9ad1c65fd3758bafe3090059f6907a37fa1c46803f239f2fe910267ae791
```

No Terminal digite:
```
rails g pundit:install && rails g responders:install
```

em **app/controllers/application_controller.rb**

```ruby
  include Pundit

  rescue_from Pundit::NotAuthorizedError, with: :permission_denied
  after_action :verify_authorized, :except => :index, unless: :devise_controller?
  after_action :verify_policy_scoped, :only => :index

  protect_from_forgery with: :exception
```

Edite config/routes.rb

```ruby
devise_for :users, controllers: { omniauth_callbacks: "users/omniauth_callbacks", sessions: 'users/sessions' }

  devise_scope :user do
    get "destroy", :to => "users/sessions#destroy", :as => :destroy_user_session
  end

  authenticated :user do
    #Put the your controller and view root for app
    root to: 'main#root', as: :authenticated_root
  end
  root to: redirect('/users/auth/ctigi_auth?provider=ctigi_auth')
```