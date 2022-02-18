# 01. First setups - RSpec, Factory Bot and Annotate
> ## in Gemfile
>> #### in development and test group add
>>     gem 'rspec-rails', '~> 5.0', '>= 5.0.1'         
>>     gem 'factory_bot_rails', '~> 6.1'
>> #### in development group add
>>     gem 'annotate', '~> 3.1', '>= 3.1.1'  
>     docker-compose exec web_infinumnetwork bundle           
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g rspec:install
> ## create a file spec/support/factory_bot.rb and add
>>     RSpec.configure do |config|
>>       config.include FactoryBot::Syntax::Methods
>>     end
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g annotate:install
# 02. Create the models
> ## User
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model user username:uniq first_name last_name email:uniq is_public:boolean
>> ## in migration file in create_table :user ... end change all
>>     t.string :username, null: false
>>     t.string :first_name, null: false
>>     t.string :last_name
>>     t.string :email, null: false
>>     t.boolean :is_public, null: false, default: true        
>>     t.timestamps
> ## Bond
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model bond user_id:bigint friend_id:bigint state
>> ## in migration file in def change ... end change all
>>     create_table :bonds do |t|
>>       t.bigint :user_id, null: false
>>       t.bigint :friend_id, null: false
>>       t.string :state, null: false
>>       t.timestamps
>>     end
>>     add_index :bonds, [:user_id, :friend_id], unique: true
>>     add_foreign_key :bonds, :users, column: :user_id
>>     add_foreign_key :bonds, :users, column: :friend_id
> ## Post
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model post user_id:bigint thread_id:bigint postable:references{polymorphic}
>> ## in migration file after create_table ... end add
>>     add_foreign_key :posts, :users, column: :user_id
>>     add_foreign_key :posts, :posts, column: :thread_id
> ## Picture
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model picture post_id:bigint caption
>> ## in migration file in def change ... end change all
>>     create_table :pictures do |t|
>>       t.bigint :post_id, null: false
>>       t.string :caption
>>       t.timestamps
>>     end
>>     add_foreign_key :pictures, :posts
> ## Status
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model status text
>> ## in migration file after t.string :text add
>>     , null: false
> ## Place
>> #### in Gemfile change gem 'pg', '~> 1.1' with  
>>>     gem 'pg', '\~> 1.2', '>= 1.2.3'  
>>>     gem 'activerecord-postgis-adapter', '~> 7.0', '>= 7.0.1'  
>> #### in config/database.yml change adapter: postgresql with  
>>>    adapter: postgis 
>> #### 
>>    docker-compose exec web_infinumnetwork bundle
>> #### in docker-compose.yml in database_infinumnetwork: change postgres with
>>>     postgis/postgis
>>     docker-compose exec web_infinumnetwork bundle exec rake db:gis:setup
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model Place locale coordinate:st_point name place_type
>> ## in migration file in def change ... end change all
>>     create_table :places do |t|
>>       t.string :locale, null: false
>>       t.st_point :coordinate,
>>       geographic: true,
>>       has_z: true,
>>       null: false
>>       t.string :name, null: false
>>       t.string :place_type, null: false
>>       t.timestamps
>>     end
>>     add_index :places, :locale
>>     add_index :places, :coordinate, using: :gist
>>     add_index :places, [:locale, :coordinate], unique: true
> ## Sight
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g model Sight place:references activity_type
>> ## in migration file after t.string :activity_type add
>>     , null: false
>> ####
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails db:migrate
> ## Validating Data
>> ## in app/models/user.rb add
>>     validates :email, uniqueness: true
>>     validates :username, uniqueness: true
>>     validates :first_name, presence: true
>>     validates :email, format: {with: URI::MailTo::EMAIL_REGEXP, message: "must be a valid email address"}
> ## Restricting Possible Value
>> ## in app/models/sight.rb add
>>     ACTIVITY_TYPES = [
>>       CHECKIN = "checkin",
>>      CHECKOUT = "checkout"
>>     ].freeze
>>     validates :activity_type, inclusion: {in: ACTIVITY_TYPES }
>> ## in app/models/place.rb add
>>     PLACE_TYPES = [
>>       RESTAURANT = "restaurant",
>>       COFFEE_SHOP = "coffee_shop",
>>       MALL = "mall",
>>       HOTEL = "hotel",
>>       OTHER = "other",
>>     ].freeze
>>     validates :place_type, inclusion: {in: PLACE_TYPES }
>> ## in app/models/bond.rb add
>>     STATES = [
>>       REQUESTING = "requesting",
>>       FOLLOWING = "following",
>>       BLOCKING = "blocking",
>>     ].freeze
>>     enum state: {
>>       requesting: REQUESTING,
>>       following: FOLLOWING,
>>       blocking: BLOCKING
>>     }
>>     validates :state, presence: true
>>     scope :following, -> { where(state: FOLLOWING) }
> ## Setup models relationship
>> ## in app/models/post.rb add
>>     belongs_to :user
>>     belongs_to :thread, class_name: "Post", optional: true
>> ## in app/models/bond.rb add
>>     belongs_to :user
>>     belongs_to :friend, class_name: "User"
>> ## in app/models/picture.rb add
>>     belongs_to :post   
>> ## in app/models/post.rb add
>>     has_many :pictures
>> ## in app/models/user.rb add
>>     scope :following, -> { where(state: FOLLOWING)}
>>     scope :requesting, -> { where(state: REQUESTING)}
>>     scope :blocking, -> { where(state: BLOCKING)}
>>     has_many :posts
>>     has_many :bonds
>>     has_many :followings,
>>       -> { Bond.following },
>>       through: :bonds,
>>       source: :friend  
>>     has_many :follow_requests,
>>       -> { Bond.requesting },
>>       through: :bonds,
>>       source: :friend  
>>     has_many :inward_bonds,
>>       class_name: "Bond",
>>       foreign_key: :friend_id   
>>     has_many :followers,
>>       -> { Bond.following },
>>       through: :inward_bonds,
>>       source: :user
> ## Create a callback to capitalize first name
>> ## in app/models/user.rb add
>>     before_save :ensure_proper_name_case
>>     ...
>>     private
>>        def ensure_proper_name_case
>>            self.first_name = first_name.capitalize
>>        end
# 03. Session and Authentication
> ## Setting up tailwind
>> #### in Dockerfile after nodejs yarn add npm                     
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork npm install tailwindcss@1.9.6 --save-dev
>> #### in app/javascript/ create a folder css 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork npx tailwindcss init app/javascript/css/tailwind.js
>> #### create a file app/javascript/css/application.css and add
>>     @import "tailwindcss/base";
>>     @import "tailwindcss/components";
>>     @import "tailwindcss/utilities";
>> #### in app/javascript/packs/application.js add
>>     import '../css/application'
>> #### in postcss.config.js after require('postcss-flexbugs-fixes'), add
>>     require('tailwindcss')('./app/javascript/css/tailwind.js'),
>>     require('autoprefixer'),
> ## Authentication with Devise
>> #### in Gemfile add
>>     gem 'devise', '~> 4.7', '>= 4.7.3'
>> ####
>>     docker-compose exec web_infinumnetwork bundle
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g devise:install
>> #### in config/enviroments/development.rb add
>>     config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
>> #### in config/initializers/devise.rb change please-change-me-at-config-initializers-devise@example.com with
>>     no-reply@infinum.com
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller home index
>> #### in app/views/home/index.html.erb change all
>>     <p>Home page</p>
>> #### in config/routes.rb addl
>>     root to: 'home#index'
>> #### in app/views/layouts/application.html.erb in body add
>>     <p class="notice"><%= notice %></p>
>>     <p class="alert"><%= alert %></p>
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g devise:views
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g devise user
>> #### in migration file delete
>>     t.string :email,              null: false, default: ""
>>     add_index :users, :email,                unique: true
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails db:migrate
> ## Setting Up the layout
>> #### create a file app/views/layouts/session.html.erb and add
>>      <!DOCTYPE html>
>>      <html>
>>          <head>
>>          <title><%= yield :page_title %></title>
>>          <%= csrf_meta_tags %>
>>          <%= csp_meta_tag %>
>>          <%= stylesheet_link_tag 'application', media: 'all' %>
>>          <%= javascript_pack_tag 'application' %>
>>          <meta name="viewport"
>>              content="width=device-width, initial-scale=1.0">
>>          <meta http-equiv="X-UA-Compatible"
>>              content="ie=edge">
>>          </head>
>>          <body class="body-session">
>>          <h1 class="title hidden md:block absolute mb-6 mt-2 ml-2">
>>              <%= content_for(:page_title) %>
>>          </h1>
>>          <main class="container">
>>              <div class="m-auto w-84 md:w-96">
>>                  <%= render "layouts/alert" %>
>>                  <h1 class="title md:hidden mb-6">
>>                      <%= content_for(:page_title) %>
>>                  </h1>
>>                  <%= yield %>
>>              </div>
>>          </main>
>>          </body>
>>      </html>
>> #### create a file app/views/layouts/_alert.html.erb and add
>>      <% if notice && notice.present? %>
>>          <div class=" bg-blue-500 alert" role="alert">
>>              <%= notice %>
>>          </div>
>>      <% end %>
>>      <% if alert && alert.present? %>
>>          <div class=" bg-red-500 alert" role="alert">
>>              <%= alert %>
>>          </div>
>>      <% end %>
>> #### in app/views/layouts/application.html.erb change <p class="notice"\><%= notice %></p> \\n <p class="alert"\><%= alert %\></p\> with
>>      <%= render "layouts/alert" %>
>> #### in app/javascript/css/tailwind.js change extend: {}, with
>>      extend: {
>>            spacing: {
>>                '72': '18rem',
>>                '84': '21rem',
>>                '96': '24rem',
>>            }
>>            },
>> #### create a file app/javascript/css/common.css and add
>>      .alert {
>>          @apply text-white text-sm text-center font-medium px-4 py-3;
>>      }
>> #### create a file app/javascript/css/session.css and add
>>      .body-session{
>>          @apply bg-gray-200 font-sans h-screen w-screen;
>>      }
>>      .body-session
>>      h1.title{
>>          @apply font-hairline text-center text-4xl;
>>      }
>>      .body-session
>>      .container {
>>          @apply mx-auto flex h-full items-center;
>>      }
>>      .body-session
>>      a {
>>          @apply no-underline font-bold text-sm text-blue-400;
>>      }
>>      .body-session
>>      a:hover{
>>          @apply text-blue-500;
>>      }
>>      .body-session
>>      .alert{
>>          @apply mb-4;
>>      }
>> #### in app/javascript/css/application.css add
>>      @import "common";
>>      @import "session";
>> #### in app/controllers/application_controller.rb add
>>      layout :layout_by_resource
>>        private
>>        def layout_by_resource
>>            devise_controller? ? "session" : "application"
>>        end
> ## Customizing the Sign-Up Page
>> #### in app/views/devise/registration/new.html.erb change all
>>     <% content_for(:page_title, "Sign up") %>
>>     
>>     <%= form_for(resource,
>>     as: resource_name,
>>     url: registration_path(resource_name)) do |f| %>
>>     
>>     <div class="form-group">
>>         <%= render "devise/shared/error_messages",
>>         resource: resource %>
>>     
>>         <div class="flex flex-wrap -mx-3 mb-0 md:mb-4">
>>         <div class="w-full md:w-1/2 px-3 mb-4 md:mb-0">
>>             <%= f.label :first_name %>
>>             <%= f.text_field :first_name,
>>             autofocus: true,
>>             required: true %>
>>         </div>
>>     
>>         <div class="w-full md:w-1/2 px-3 mb-4 md:mb-0">
>>             <%= f.label :last_name %>
>>             <%= f.text_field :last_name %>
>>         </div>
>>         </div>
>>     
>>         <div class="mb-4">
>>         <%= f.label :username %>
>>         <%= f.text_field :username, required: true %>
>>         </div>
>>     
>>         <div class="mb-4">
>>         <%= f.label :email %>
>>         <%= f.email_field :email, required: true %>
>>         </div>
>>     
>>         <div class="mb-4">
>>         <%= f.label :password %>
>>         <%= f.password_field :password, required: true %>
>>         </div>
>>     
>>         <div class="mb-4">
>>         <%= f.label :password_confirmation %>
>>         <%= f.password_field :password_confirmation, required: true %>
>>         </div>
>>     
>>         <%= f.submit "Sign up", class: "cta-btn" %>
>>     </div>
>>     <% end %>
>>     
>>     <div class="text-center">
>>     <p class="text-grey-500 text-sm">
>>         Have an account?
>>         <%= link_to "Sign in", new_user_session_path %>.
>>     </p>
>>     </div>
>> #### in app/controllers/application_controller.rb add
>>     before_action :config_devise_params, if: :devise_controller?
>>      ...
>>     def config_devise_params
>>         devise_parameter_sanitizer.permit(:sign_up, keys:[
>>         :first_name,
>>         :last_name,
>>         :username,
>>         :email,
>>         :password,
>>         :password_confirmation
>>         ])
>>     end
>> #### in app/javascript/css/session.css add
>>     .body-session
>>     .form-group{
>>         @apply border-main border-t-8 bg-white rounded-lg shadow-lg;
>>         @apply p-8 mb-6;
>>     }
>>     .body-session
>>     .form-group label{
>>         @apply font-normal text-gray-600 block mb-2;
>>     }
>>     .body-session
>>     .form-group input[type="text"],
>>     .body-session
>>     .form-group input[type="email"],
>>     .body-session
>>     .form-group input[type="password"]{
>>         @apply block appearance-none w-full bg-white;
>>         @apply border border-gray-200;
>>         @apply rounded shadow;
>>         @apply px-2 py-2;
>>     }
>>     .body-session
>>     .form-group input[type="text"]:hover,
>>     .body-session
>>     .form-group input[type="email"]:hover,
>>     .body-session
>>     .form-group input[type="password"]:hover{
>>         @apply border-gray-300;
>>     }
>>     
>>     .body-session
>>     .cta-btn{
>>         @apply select-none bg-main text-white font-bold;
>>         @apply rounded shadow;
>>         @apply py-2 px-4;
>>     }
>>     .body-session
>>     .cta-btn:hover{
>>         @apply bg-main-500;
>>     }
>>     .body-session
>>     .error-box {
>>         @apply bg-red-100 border-t-4 border-red-500
>>               rounded-b text-red-900 px-4 py-3 mb-3 shadow-md;
>>     }
>>     
>>     .body-session
>>     .error-box ul {
>>         @apply pl-4;
>>         list-style: disc;
>>     }
>> #### in app/javascript/css/tailwind.js before spacing: { add
>>     colors: {
>>           main: {
>>           default: "#60b0e2",
>>           "500": "#41a1dd",
>>           }
>>         },
>> #### in app/views/devise/shared/_error_messages.html.erb change all
>>     <% if resource.errors.any? %>
>>       <div class="error-box" role="alert">
>>         <div class="flex">
>>         <div class="py-1"><svg class="fill-current h-6 w-6 text-red-500 mr-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20"><path d="M2.93 17.07A10 10 0 1 1 17.07 2.93 10 10 0 0 1 2.93 17.07zm12.73-1.41A8 8 0 1 0 4.34 4.34a8 8 0 0 0 11.32 11.32zM9 11V9h2v6H9v-4zm0-6h2v2H9V5z"/></svg></div>
>>         <div>
>>           <p class="font-bold">Request's errors</p>
>>           <ul>
>>           <% resource.errors.full_messages.each do |message| %>
>>               <li class="text-sm"><%= message %></li>
>>           <% end %>
>>           </ul>
>>         </div>
>>         </div>
>>       </div>
>>     <% end %>
> ## Customizing the Sign-in Page
>> #### in app/models/user.rb change devise :database_authenticatable, :registerable,\n :recoverable, :rememberable, :validatable, with
>>     devise :database_authenticatable, 
>>         :registerable,
>>         :recoverable, 
>>         :rememberable, 
>>         :validatable, 
>>         authentication_keys: [:login],
>>     
>>       attr_writer :login
>> #### in app/models/user.rb before private add
>>     def login
>>         @login || username || email
>>       end
>>       def self.find_authenticatable(login)
>>           where("username = :value OR email = :value", value: login).first
>>       end
>>       def self.find_for_database_authentication(conditions)
>>           conditions = conditions.dup
>>           login = conditions.delete(:login).downcase
>>           find_authenticatable(login)
>>       end
>> #### in app/views/devise/sessions/new.html.erb change all
>>     <% content_for(:page_title, "Sign in") %>
>>     <%= form_for(resource,
>>     as: resource_name,
>>     url: session_path(resource_name)) do |f| %>
>>     <div class="form-group">
>>         <div class="mb-4">
>>         <%= f.label :login, "Username / Email" %>
>>         <%= f.text_field :login, autofocus: true %>
>>         </div>
>>         <div class="mb-4">
>>         <%= f.label :password %>
>>         <%= f.password_field :password %>
>>         </div>
>>         <div class="flex item-center justify-between">
>>         <%= f.submit "Log in", class: "cta-btn" %>
>>         <%= link_to "Forgot password?", new_password_path(resource_name), class: "inline-block" %>
>>         </div>
>>     </div>
>>     <% end %>
>>     <div class="text-center">
>>         <p class="text-gray-500 text-sm">
>>               Don't have an account?
>>               <%= link_to "Create an Account",
>>               new_user_registration_path %>
>>         </p>
>>     </div>
> ## Customizing the Forgot Password Page
>> #### in app/views/devise/passwords/new.html.erb change all
>>     <% content_for(:page_title, "Forgot password") %>
>>     <%= form_for(resource, as: resource_name, url: password_path(resource_name)) do |f| %>
>>     <div class="form-group">
>>         <%= render "devise/shared/error_messages", resource: resource %>
>>         <p class="font-light text-sm text-center text-gray-600 mb-4">
>>         Please enter your email address and we will send
>>         an instruction on how to reset your password
>>         </p>
>>         <div class="mb-4">
>>         <%= f.label :login, "Username / Email", class: "text-center" %>
>>         <%= f.email_field :login, autofocus: true, require: true %>
>>         </div>
>>         <%= f.submit "Submit", class: "cta-btn w-full" %>
>>     </div>
>>     <% end %>
>>     <div class="text-center">
>>         <p class="text-gray-500 text-sm">
>>               Have the password?
>>               <%= link_to "Sign in", new_user_session_path %>
>>         </p>
>>     </div>
>> #### in app/models/user.rb after authentication_keys: [:login], add
>>        reset_password_keys: [:login],
>> #### in app/models/user.rb before private add
>>     def self.send_reset_password_instructions(conditions)
>>         recoverable = find_recoverable_or_init_with_errors(conditions)
>>     
>>         if recoverable.persisted?
>>         recoverable.send_reset_password_instructions
>>         end
>>         recoverable
>>       end
>>     
>>       def self.find_recoverable_or_init_with_errors(conditions)
>>           conditions = conditions.dup
>>           login = conditions.delete(:login).downcase
>>           recoverable = find_authenticatable(login)
>>     
>>           unless recoverable
>>           recoverable = new(login: login)
>>           recoverable.errors.add(:login, login.present? ? :not_found : :blank)
>>           end
>>           recoverable
>>       end
> ## Customizing the Reset Password Page
>> #### in Gemfile add
>>     gem 'letter_opener_web', '~> 1.4'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>> #### in config/routes.rb add
>>     if Rails.env.development?
>>       mount LetterOpenerWeb::Engine, at: "/letter_opener"
>>     end
>> #### in config/enviroments/development.rb add
>>     config.action_mailer.delivery_method = :letter_opener_web
>> #### in app/views/devise/passwords/edit.html.erb change all
>>     <% content_for(:page_title, "Reset password") %>
>>     <%= form_for(resource, 
>>     as: resource_name, 
>>     url: password_path(resource_name), 
>>     html: { method: :put }) do |f| %>
>>     <div class="form-group">
>>         <%= render "devise/shared/error_messages", resource: resource %>
>>         <%= f.hidden_field :reset_password_token %>
>>         <div class="mb-4">
>>         <%= f.label :password, "New password" %>
>>         <%= f.password_field :password, autofocus: true %>
>>         </div>
>>         <div class="mb-4">
>>         <%= f.label :password_confirmation, "Confirm new password" %>
>>         <%= f.password_field :password_confirmation %>
>>         </div>
>>         <%= f.submit "Change my password", class: "cta-btn w-full" %>
>>     </div>
>>     <% end %>
> ## Proper Home Page
>> #### in Gemfile add
>>     gem 'evil_icons', '~> 1.10', '>= 1.10.1'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>> #### in app/assets/stylesheets/application.css add
>>     *= require evil-icons
>> #### in app/views/layout/application.html.erb before </head> add
>>     <%= evil_icons_sprite %>
>> #### in app/views/home/index.html.erb change all
>>     <div class="home">
>>       <div class="bg-indigo-700 h-1"></div>
>>       <div class="container mx-auto">
>>         <header>
>>           <div class="flex items-center flex-shrink-0">
>>            <h1 class="title">infinumnetwork</h1>
>>           </div>
>>           <div class="actions">
>>            <div class="relative">
>>              <% if current_user %>
>>                <%= render "action_button",
>>                caption: "Sign out",
>>                icon: "ei-chevron-right",
>>                link: destroy_user_session_path,
>>                method: :delete %>
>>              <% else %>
>>                <%= render "action_button",
>>                caption: "Sign in",
>>                icon: "ei-chevron-right",
>>                link: new_user_session_path %>
>>              <% end %>
>>            </div>
>>           </div>
>>         </header>
>>       </div>
>>       <div class="relative">
>>         <div class="theatre container">
>>           <div class="center">
>>            <h1 class="heading">
>>              It's the connection that matter
>>            </h1>
>>            <p class="text-gray-700 text-xl md:pb-4">
>>              <% unless current_user %>
>>                <%= link_to "Let's join", new_user_registration_path %>
>>              <% end %>
>>                discover the world around you
>>            </p>
>>           </div>
>>         </div>
>>       </div>
>>     </div>
>> #### create a file app/views/home/_action_button.html.erb and add
>>     <% method = local_assigns.fetch(:method, :get) %>
>>     <%= link_to link, class: "action", method: method do %>
>>         <span class="mr-4"><%= caption %></span>
>>         <%= evil_icon icon, size: :s, class: "arrow" %>
>>     <% end %>
>> #### in app/javascript/css/common.css add
>>     a{
>>         @apply no-underline text-blue-400;
>>     }
>>     
>>     a:hover{
>>         @apply text-blue-500;
>>     }
>> #### create a file app/javascript/css/home.css and add
>>     .home
>>     header{
>>         @apply w-full p-2 flex items-center justify-between flex-wrap;
>>     }
>>     .home
>>     header .title{
>>         @apply font-extrabold text-2xl;
>>     }
>>     .home
>>     .heading{
>>         @apply font-semibold text-gray-900 text-4xl pt-8;
>>     }
>>     .home
>>     .actions {
>>         @apply w-auto flex items-center justify-end;
>>     }
>>     .home
>>     .action{
>>         @apply flex flex-row rounded-full py-2 pl-6 pr-2;
>>         @apply bg-indigo-700 text-white shadow;
>>         @apply items-center justify-center text-base;
>>     }
>>     .home
>>     .action .arrow{
>>         @apply flex items-center justify-center;
>>         @apply bg-teal-500 rounded-full w-6 h-6 text-xs;
>>     }
>>     .home
>>     .theatre{
>>         @apply m-auto pt-8 pb-16;
>>     }
>>     .home
>>     .theatre .center{
>>         @apply flex flex-col justify-center items-center text-center px-4;
>>     }
>>     @screen md{
>>         .home
>>         .header {
>>            @apply px-0;
>>         }
>>         .home
>>         .header .title{
>>            @apply text-4xl;
>>         }
>>         .home
>>         .heading{
>>            @apply pt-16 pb-2;
>>         }
>>         .home
>>         .theatre{
>>            @apply pt-32 pb-32;
>>         }
>>     }
>> #### in app/javascript/css/application.css add
>>     @import "home";
> ## Email Makeover
>> #### in Gemfile add
>>     gem 'premailer-rails', '~> 1.11', '>= 1.11.1'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>> #### in app/views/layouts/mailer.html.erb change all
>>     <!DOCTYPE html>
>>     <html>
>>     <head>
>>       <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
>>       <style>
>>       body {
>>         font-family: 'Lato','Helvetica Neue',Helvetica,Arial,sans-serif;
>>       }
>>       .content {
>>         background: #f4f4f4;
>>         text-align: center;
>>         width: 100%;
>>         padding: 24px 0 16px 0;
>>       }
>>       .container {
>>         text-align: left;
>>         display: inline-block;
>>         width: 70%;
>>         max-width: 600px;
>>         min-width: 280px;
>>       }
>>       .line {
>>         padding: 0;
>>         display: block;
>>         height: 2px;
>>       }
>>       .top.line { background: #f6f6f6; }
>>       .bottom.line { background: #eaeaea; }
>>       .card-outset {
>>         border: 1px solid #f0f0f0;
>>         border-radius: 15px;
>>       }
>>       .card-inset {
>>         border: 1px solid #eaeaea;
>>         border-radius: 15px;
>>         padding: 24px 32px 24px 32px;
>>         color: #444;
>>         background:#fff;
>>       }
>>       .button {
>>         display: inline-block;
>>         background: #60b0e2;
>>         color: #fafafa;
>>         font-weight: 500;
>>         border-radius: 0.25rem;
>>         box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
>>         padding: 0.5rem 1rem;
>>         text-decoration: none;
>>       }
>>       p {
>>         line-height: 24px;
>>       }
>>       </style>
>>     </head>
>>     <body>
>>       <div class="content">
>>         <div class="container">
>>           <div class="card-outset">
>>            <div class="card-inset">
>>                <%= yield %>
>>            </div>
>>           </div>
>>         </div>
>>       </div>
>>     </body>
>>     </html>
>> #### in config/application.rb before class end add
>>     config.to_prepare do
>>       Devise::Mailer.layout "mailer"
>>     end
>> #### in app/views/devise/mailer/password_change.html.erb add
>>     <h1>Password changed</h1>
>> #### in app/views/devise/mailer/reset_password_instructions.html.erb in the beginning add
>>     <h1>Reset your password</h1>
>> #### in app/views/devise/mailer/reset_password_instructions.html.erb after @token add
>>     , class: "button"
# 04. Building the Timeline
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller Timelines index show --no-test-framework --no-assets
> #### in config/routes.rb change get 'timelines/index' \n get 'timelines/show' with
>     authenticate :user do
>      resources :timelines,
>      only: [:index, :show],
>     end
> ## Preparing the Layout
>> #### create a file app/views/layouts/_header.html.erb and add
>>     <head>
>>       <% if content_for?(:page_title) %>
>>         <title>infinumNetwork - <%= yield :page_title %></title>
>>       <% else %>
>>         <title>infinumNetwork</title>
>>       <% end %>
>>       <%= csrf_meta_tags %>
>>       <%= csp_meta_tag %>
>>       <%= stylesheet_link_tag 'application', media: 'all' %>
>>       <%= javascript_pack_tag 'application' %>
>>       <meta name="viewport" content="width=device-width, initial-scale=1.0">
>>       <meta http-equiv="X-UA-Compatible" content="ie=edge">
>>       <%= evil_icons_sprite %>
>>     </head>
>> #### in app/views/layouts/application.html.erb and app/views/layouts/session.html.erb replace <head>...</head> with
>>       <%= render "layouts/header" %>
>> #### create a file app/views/layouts/member/_navbar.html.erb and add
>>     <nav class="topnav">
>>       <div class="flex item-center flex-shrink-0">
>>         <%= link_to timelines_path do %>
>>           <h1>infinumnetwork</h1>
>>         <% end %>
>>       </div>
>>       <div class="block flex-grow flex items-center w-auto">
>>         <div class="text-sm flex-grow">
>>           <%= link_to timelines_path, 
>>             class: "linked-icon #{"active" if on_bunch?}" do %>
>>             <%= evil_icon "ei-timeline" %>
>>           <% end %>
>>           <%= link_to timeline_path(current_user),
>>             class: "linked-icon #{"active" if on_self?}" do %>
>>             <%= evil_icon "ei-user" %>
>>           <% end %>
>>         </div>
>>         <div>
>>           <%= link_to destroy_user_session_path,
>>             class: "linked-icon sign-out",
>>             method: :delete do %>
>>             <%= evil_icon "ei-external-link" %>
>>           <% end %>
>>         </div>
>>       </div>
>>     </nav>
>> #### in app/models/user.rb before def login add
>>     def to_param
>>       username
>>     end
>> #### in config/routes.rb after only: [:index, :show], add
>>      param: :username
>> #### in app/helpers/timelines_helper.rb add
>>     def on_timeline?
>>       controller_path == "timelines"    
>>     end
>>     def on_bunch?
>>       on_timeline? && action_name == "index"
>>     end
>>     def on_self?
>>       on_timeline? && action_name == "show" && params[:username] == current_user.username
>>     end
>> #### in app/views/layouts/_header.html.erb add
>>     <svg xmlns="http://www.w3.org/2000/svg" style="display: none;">
>>       <symbol id="ei-timeline-icon" viewBox="0 0 50 50">
>>       <path d="M42 20h-2v-5c0-.6-.4-1-1-1H11c-.6
>>       0-1 .4-1 1v5H8v-5c0-1.7 1.3-3 3-3h28c1.7
>>       0 3 1.3 3 3v5z"/>
>>       <path d="M37 40H13c-1.7 0-3-1.3-3-3V20h2v17c0
>>       .6.4 1 1 1h24c.6 0 1-.4 1-1V20h2v17c0
>>       1.7-1.3 3-3 3z"/>
>>       <path d="M8 18h34v2H8z"/>
>>       </symbol>
>>     </svg>
>> #### in app/javascript/css/tailwind.js change inside extend: { } with
>>     colors: {
>>       main: {
>>       default: "#60b0e2",
>>       "200": "#6cc1ff",
>>       "500": "#41a1dd",
>>       "800": "#04609a",
>>       },
>>       dark: {
>>       "400": "#8a8a8a",
>>       "600": "#343538",
>>       "700": "#2a2b2d",
>>       "800": "#18191a",
>>       }
>>     },
>>     spacing: {
>>       '14': '3.5rem',
>>       '72': '18rem',
>>       '84': '21rem',
>>       '96': '24rem',
>>       '168': '42rem',
>>       '192': '48rem',
>>         }
>> #### create a file app/javascript/css/member/nav.css and add
>>     .body-member
>>     nav.topnav{
>>       @apply flex flex-wrap items-center justify-between;
>>       @apply pl-6 pr-6 pt-1 pb-1;
>>       @apply bg-dark-700;
>>     }
>>     .body-member
>>     nav.topnav h1{
>>       @apply font-semibold text-2xl text-dark-400;
>>       @apply mr-6;
>>     }
>>     .body-member
>>     a.linked-icon{
>>       @apply inline-block mt-0 mr-3 text-main-200;
>>     }
>>     .body-member
>>     a.linked-icon:hover, a.linked-icon.active{
>>       @apply text-teal-200;
>>     }
>>     .body-member
>>     a.linked-icon.active .icon{
>>       @apply border-teal-200 !important;
>>       border-bottom: 1px solid;
>>     }
>>     .body-member
>>     a.linked-icon .icon,
>>     .body-member
>>     nav.topnav h1{
>>       @apply border-dark-700 !important;
>>       border-bottom: 1px solid;
>>     }
>>     .body-member
>>     a.linked-icon .icon{
>>       width: 40px;
>>       height: 40px;
>>     }
>>     .body-member
>>     a.linked-icon.sign-out{
>>       @apply mr-0;
>>     }
>> #### create a file app/views/layouts/member.html.erb and add
>>     <!DOCTYPE html>
>>     <html>
>>         <%= render "layouts/header" %>
>>     <body class="body-member dark">
>>       <main class="container sm:w-full sm:max-w-full">
>>         <div class="m-auto w-full md:w-192">
>>           <%= render "layouts/member/navbar" %>
>>           <%= render "layouts/alert" %>
>>           <div class="container p-6 md:pr-0 md:pl-0">
>>            <div class="m-auto w-full md:w-168">
>>              <%= yield %>
>>            </div>
>>           </div>
>>         </div>
>>       </main>
>>     </body>
>>     </html>
>> #### create a file app/javascript/css/member.css and add
>>     @import "member/nav";
>>     .body-member{
>>         @apply bg-gray-100 font-sans;
>>     }
>>     .body-member
>>     .container{
>>         @apply mx-auto;
>>     }
>>     .body-member.dark{
>>         @apply bg-dark-800;
>>         @apply text-gray-100;
>>     }
>> #### in app/javascript/css/application.css add
>>     @import "member";
>> #### in app/controllers/application_controller.rb change def layout_by_resource...end with
>>     def member_controller?
>>       return false if controller_path ==" home"
>>       true
>>     end
>>     def layout_by_resource
>>       case
>>       when devise_controller? then "session" 
>>       when member_controller? then "member"  
>>       else "application"
>>       end
>>     end
> ## Working on the mass timeline
>> #### in app/controllers/timelines_controller.rb change def index ... end with
>>     def index
>>       @posts = Post.not_reply.where(user_id:[
>>       current_user.id,
>>       *current_user.followings.pluck(:id)
>>       ]).includes(postable: [:place]).order("created_at DESC")
>>     end
>> #### in app/models/post.rb add
>>     scope :not_reply, -> { where(thread_id: nil)}
>> #### create a file app/views/timelines/_line.html.erb and add
>>     <% user = post.user %>
>>     <% postable = post.postable %>
>>     <div class="line flex" data-post-path="<%= post_path(post) %>">
>>       <div class="profile-container">
>>         <%= image_tag user.profile_picture_url %>
>>       </div>
>>     
>>       <div class="content">
>>         <div class="identifier">
>>           <%= link_to timeline_path(user) do %>
>>           <span class="name"><%= user.name %></span>
>>           <span class="username">@<%= user.username %></span>
>>           <% end %>
>>         </div>
>>         <% if postable.is_a?(Status) %>
>>           <%= simple_format post.postable.text %>
>>         <% elsif postable.is_a?(Sight) %>
>>           <div class="flex items-center">
>>            <%= evil_icon "ei-location" %>
>>            <p>
>>              <%= humanized_activity_type(postable) %>
>>              <%= postable.place.name %>
>>            </p>
>>           </div>
>>         <% end %>
>>       </div>
>>     </div>     
>>     <% if post.replies.any? %>
>>       <div class="replies">
>>         <% post.replies.each do |reply| %>
>>           <%= render "timelines/line", post: reply %>
>>         <% end %>
>>       </div>
>>     <% end %>
>> #### in app/models/post.rb before has_many :pictures add
>>     has_many :replies, class_name: "Post", foreign_key: "thread_id"
>> #### create a file app/views/timelines/_all.html.erb and add
>>     <div class="timeline">
>>       <% @posts.each do |post| %>
>>         <div class="line-group">
>>           <%= render "timelines/line", post: post %>
>>         </div>
>>       <% end %>
>>     </div>
>> #### in app/helpers/timelines_helper.rb add
>>     def humanized_activity_type(sight)
>>       case sight.activity_type
>>       when Sight::CHECKIN then "checked in at"
>>       when Sight::CHECKOUT then "checked out from"
>>       end
>>     end
>> #### in app/models/user.rb before def to_param add
>>     def name
>>       if last_name
>>       "#{first_name} #{last_name}"
>>       else
>>       first_name
>>       end
>>     end
>>     def profile_picture_url
>>       @profile_pciture_url ||= begin
>>       hash = Digest::MD5.hexdigest(email)
>>       "https://www.gravatar.com/avatar/#{hash}?d=wavatar"
>>       end
>>     end
>> #### in app/views/timelines/index.html.erb change all
>>     <%= render "timelines/all" %>
>> #### create a file app/javascript/css/member/timeline.css and add
>>     .body-member
>>     .timeline {
>>       @apply mt-2;
>>     }
>>     .body-member
>>     .timeline .line-group{
>>       @apply mb-2;
>>       @apply rounded overflow-hidden;
>>     }
>>     .body-member
>>     .timeline .line{
>>       @apply p-3;
>>       @apply bg-dark-700;
>>     }
>>     .body-member
>>     .timeline .line .profile-container{
>>       @apply w-14;
>>     }
>>     .body-member
>>     .timeline .line .profile-container img {
>>       @apply float-right;
>>       @apply rounded-full;
>>       height: 44px;
>>       width: 44px;
>>     }
>>     .body-member
>>     .timeline .line .content {
>>       @apply w-full;
>>       @apply pr-3 pl-3;
>>     }
>>     .body-member
>>     .timeline .line .identifier{
>>       @apply flex items-center w-full;
>>     }
>>     .body-member
>>     .timeline .line .identifier a {
>>       @apply text-gray-100;
>>     }
>>     .body-member
>>     .timeline .line .identifier a:hover .name{
>>       @apply underline;
>>     }
>>     .body-member
>>     .timeline .line .username {
>>       @apply text-xs;
>>       @apply ml-2;
>>       @apply text-gray-500;
>>       @apply no-underline;
>>     }
>>     .body-member
>>     .timeline .line .name {
>>       @apply font-bold;
>>       @apply text-sm;
>>     }
>>     .body-member
>>     .timeline .line .name:hover {
>>       @apply underline;
>>     }
>> #### in app/javascript/css/member.css add
>>     @import "member/timeline";
>> #### in app/views/layouts/member.html.erb change <%= render "layouts/member/navbar" %> with
>>     <% if current_user %>
>>       <%= render "layouts/member/navbar" %>
>>     <% end %>
> ## Use the Decorator Pattern
>> #### in Gemfile add
>>     gem 'active_decorator', '~> 1.3', '>= 1.3.4'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle 
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g decorator User
>> #### move name and profile_picture_url from app/models/user.rb to app/decorators/user_decorator.rb
>> #### in app/helpers/timeline_helper.rb delete def humanized_activity_type(sight) ... end
>> #### create a file app/decorators/sight_decorator.rb and add
>>     module SightDecorator
>>       def humanized_activity_type
>>         case activity_type
>>         when Sight::CHECKIN then "checked in at"
>>         when Sight::CHECKOUT then "checked out from"
>>         end
>>       end
>>     end
>> #### in app/views/timelines/_line.html.erb change <%= humanized_activity_type(postable) %> with
>>     <%= postable.humanized_activity_type %>
> ## Building the User’s Timeline
>> #### in app/views/timelines/show.html.erb change all
>>     <%= render "timelines/all" %>
>> #### in app/controllers/timelines_controller.rb in def show ... end add
>>     @posts = Post.written_by(params[:username])
>>       .not_reply
>>       .order("created_at DESC")
>> #### in app/models/post.rb add
>>     scope :written_by, -> (username) {
>>       poster = User.find_by_username(username)
>>       where(user: poster)
>>     }
> ## Say Something
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller Posts create --no-test-framework --no-assets
>> #### in config/routes.rb delete get 'posts/create'
>> #### in config/routes.rb after param: :username, (inline with resources :timelines) add
>>     resources :posts, only: [:create, :show]
>> #### delete app/views/posts/create.html.erb
>> #### create a file app/views/posts/_form.html.erb and add
>>     <% form_id = "poster-#{SecureRandom.hex(3)}" %>
>>     <div class="poster flex p-3">
>>       <%= form_for Post.new, html: { id: form_id } do |f| %>
>>         <%= f.hidden_field :postable_type, value: "Status" %>
>>         <%= f.text_area :status_text,
>>           required: true,
>>           placeholder: "What's happening?" %>
>>         <%= f.submit "Say", class: "submit-btn" %>
>>       <% end %>
>>     </div>
>>     <script type="text/javascript">
>>       var clickHandler = (evt) => {
>>         var formElm = evt.target.closest("form")
>>         var textareaElm = formElm.querySelector("textarea")
>>         textareaElm.focus()
>>       }
>>       document.querySelector("#<%= form_id %>").addEventListener("click", clickHandler, false)
>>     </script>
>> #### in app/views/timelines/index.html.erb in the begining add
>>     <%= render "posts/form" %>
>> #### in app/models/post.rb add
>>     attr_accessor :status_text
>> #### create a file app/javascript/css/member/poster.css and add
>>     .body-member
>>     .poster {
>>       @apply bg-dark-700;
>>     }
>>     .body-member
>>     .poster form {
>>       @apply w-full;
>>     }
>>     .body-member.dark
>>     .poster form textarea {
>>       @apply bg-dark-700 w-full;
>>       @apply resize-none;
>>       @apply outline-none;
>>     }
>>     .body-member
>>     .poster .submit-btn {
>>       @apply rounded-full p-2 w-full float-right; 
>>       @apply bg-indigo-800 text-white shadow;
>>       color: #828d9f;
>>       cursor: pointer;
>>     }
>>     @screen md{
>>       .body-member
>>       .poster .submit-btn {
>>           @apply w-16;
>>       }
>>     }
>>     .body-member
>>     .poster .submit-btn:hover {
>>       @apply bg-indigo-700 text-white;
>>     }
>>     .body-member
>>     .poster form:focus-within > .submit-btn,
>>     .body-member
>>     .poster form:active >.submit-btn{
>>       @apply bg-indigo-700 text-white;
>>     }
>> #### in app/javascript/css/member.css add
>>     @import "member/poster";
> ## Doing the Backend Work
>> #### in app/controllers/post_controller.rb in def create add
>>     is_posted = Post::Creator.call(
>>       current_user,
>>       permitted_params
>>       )
>>       unless is_posted
>>       flash[:alert] = "Something went wrong"
>>       end
>>       redirect_back fallback_location: timelines_path
>> #### in app/controllers/post_controller.rb at the end add
>>     private
>>       def permitted_params
>>         params.require(:post).permit(
>>         :postable_type,
>>         :status_text,
>>         )
>>       end
>> #### create a file app/services/application_service.rb and add
>>     class ApplicationService
>>       def self.call(*args)
>>         new(*args).call
>>       end
>>     end
>> #### create a file app/services/post/creator.rb and add
>>     class Post::Creator < ApplicationService
>>       attr_accessor :creator, :params, :post
>>       private :creator, :params, :post
>>       def initialize(creator, params)
>>         @creator = creator
>>         @params = params
>>         @post = Post.new
>>       end
>>       def call
>>         case postable_type
>>         when "Status" then create_a_status_update
>>         else false
>>         end
>>       rescue
>>         false
>>       end
>>       private
>>       def postable_type
>>         @postable_type ||= params.fetch(:postable_type)
>>       end
>>       def status_text
>>         @status_text ||= params.fetch(:status_text)
>>       end
>>       def create_a_status_update
>>         status = Status.new(text: status_text)
>>         post.postable = status
>>         post.user = creator
>>         post.thread = thread
>>         post.save
>>         post.persisted?
>>       end
>>     end
> ## Posting a Comment
>> #### create a file app/views/layouts/_inside_modal.html.erb and add
>>     <div class="modal opacity-0 pointer-events-none" data-modal-class="<%= modal_class %>">
>>       <div class="modal-overlay js-modal-overlay"></div>
>>       <div class="modal-container">
>>         <div class="js-modal-close close-top-left">
>>           <%= evil_icon "ei-close" %>
>>           <span class="text-sm">(Esc)</span>
>>         </div>
>>         <div class="modal-content">
>>           <div class="title-bar">
>>            <p class="title"><%= title %></p>
>>            <div class="js-modal-close cursor-pointer z-50">
>>                <%= evil_icon "ei-close" %>
>>            </div>
>>           </div>
>>           <div class="modal-body">
>>            <%= yield %>
>>           </div>
>>         </div>
>>       </div>
>>     </div>
>> #### create a file app/javascript/css/modal.css and add
>>     body.modal-active {
>>       @apply overflow-x-hidden;
>>       @apply overflow-y-visible !important;
>>     }
>>     .modal {
>>       @apply fixed w-full h-full top-0 left-0;
>>       @apply flex items-center justify-center;
>>       @apply z-10;
>>     }
>>     .modal
>>     .modal-overlay {
>>       @apply w-full h-full;
>>       @apply absolute bg-gray-900 opacity-50;
>>     }
>>     .modal
>>     .modal-container {
>>       @apply w-11/12 max-w-lg mx-auto overflow-y-auto;
>>       @apply bg-dark-700 rounded shadow-lg z-50;
>>       border: 1px solid #212121;
>>     }
>>     .modal
>>     .modal-container .close-top-left {
>>       @apply absolute top-0 right-0;
>>       @apply flex flex-col items-center;
>>       @apply text-white text-sm;
>>       @apply cursor-pointer mt-4 mr-4 z-50;
>>     }
>>     .modal
>>     .modal-container .modal-content {
>>       @apply py-4 px-6;
>>       @apply text-left;
>>     }
>>     .modal
>>     .modal-container .title-bar {
>>       @apply flex justify-between items-center;
>>       @apply pb-3;
>>     }
>>     .modal
>>     .modal-container .title-bar .title {
>>       @apply text-2xl font-bold;
>>     }
>> #### in app/javascript/css/application.css add
>>     @import "modal";
>> #### create a file app/javascript/packs/modal.js and add
>>     window.toggleModal = (modalClass) => {
>>       const modalIdentifier = `[data-modal-class=${modalClass}]`
>>       const body = document.querySelector("body")
>>       const modal = document.querySelector(modalIdentifier)
>>       modal.classList.toggle("opacity-0")
>>       modal.classList.toggle("pointer-events-none")
>>       body.classList.toggle("modal-active")
>>     }
>>     window.closeAllModal = () => {
>>       document.body.classList.remove("modal-active")
>>       document.querySelectorAll(".modal").forEach((modal) => {
>>         if (!modal.classList.contains("opacity-0")) {
>>           modal.classList.add("opacity-0")
>>           modal.classList.add("pointer-events-none")
>>         }
>>       })
>>     }
>>     document.addEventListener("DOMContentLoaded", () => {
>>       document.addEventListener("click", (e) => {
>>         if (e.target) {
>>           var classes = e.target.classList
>>           const modalElm = e.target.closest("[data-modal-class]")
>>           if (!modalElm) { return }
>>           const modalClass = modalElm.getAttribute("data-modal-class")
>>           if (classes.contains("js-modal-overlay")) {
>>            e.preventDefault()
>>            window.toggleModal(modalClass)
>>           } else if (e.target.parentElement) {
>>            var parentClasses = e.target.parentElement.classList
>>            if (parentClasses.contains("js-modal-close")) {
>>              e.preventDefault()
>>              window.toggleModal(modalClass)
>>            } else if (parentClasses.contains("js-modal-open")) {
>>              e.preventDefault()
>>              window.closeAllModal()
>>              window.toggleModal(modalClass)
>>            }
>>           }
>>         }
>>       })
>>       document.addEventListener("keydown", (evt) => {
>>         evt = evt || window.event
>>         var key = evt.key || evt.keyCode
>>         if (key === "Escape" || key === "Esc" || key === 27) {
>>           window.closeAllModal()
>>         }
>>       })
>>     })
>> #### in app/javascript/packs/application.js add
>>     import './modal'
>> #### in app/views/posts/_form.html.erb after <% form_id = "poster-#{SecureRandom.hex(3)}" %\> add
>>     <% thread = local_assigns[:thread] %>
>> #### in app/views/posts/_form.html.erb after <%= f.hidden_field :postable_type, value: "Status" %\> add
>>     <%= f.hidden_field :thread_id, value: thread&.id %>
>> #### in app/controllers/post_controller.rb after :status_text, add
>>     :thread_id,
>> #### in app/services/post/creator.rb before def create_a_status_update add
>>     def thread
>>       @thread ||= begin
>>       thread_id = params[:thread_id].presence
>>       Post.find(thread_id) if thread_id
>>       end
>>     end
>> #### in app/views/timelines/_line.html.erb after <% postable = post.postable %\> add
>>     <% show_replies = local_assigns.fetch(:show_replies, false) %>
>>     <%= render "layouts/inside_modal",
>>       title: "Send a reply",
>>       modal_class: "comment_modal_#{post.id}" do %>
>>       <%= render "posts/form", thread: post %>
>>     <% end %>
>> #### in app/views/timelines/_line.html.erb after <% if postable.is_a?(Status) %\> ... elseif ...end add
>>     <div class="controls">
>>       <%= link_to "#" do %>
>>         <div class="control js-modal-open" data-modal-class="comment_modal_<%= post.id %>">
>>         <%= evil_icon "ei-comment" %>
>>         <% if post.replies.any? %>
>>           <span>&nbsp;<%= post.replies.count %></span>
>>         <% end %>
>>         </div>
>>       <% end %>
>>     </div>
>> #### in app/javascript/css/member/timeline.css add
>>     .body-member
>>     .timeline .line .controls {
>>       @apply mt-2;
>>       @apply flex items-center justify-between flex-wrap;
>>     }
>>     .body-member
>>     .timeline .line .control {
>>       @apply flex items-center flex-shrink-0;
>>       color: #a0aec0;
>>     }
>>     .body-member
>>     .timeline .line .controls .icon {
>>       @apply rounded-full;
>>     }
>>     .body-member
>>     .timeline .line .controls .icon:hover {
>>       @apply bg-teal-100;
>>       @apply text-dark-800;
>>       transition: all 0.25s ease;
>>     }
>>     .body-member
>>     .timeline .line .controls .icon:focus-within {
>>       @apply bg-teal-100;
>>       @apply text-dark-800;
>>     }
>>     .body-member
>>     .timeline .line .controls a:hover {
>>       @apply text-teal-200;
>>     }
>> #### in app/views/posts/_form.html.erb change <div class="poster flex p-3"\> with
>>     <div class="poster flex <%= "p-3" unless thread %>">
# 05. Pictures
> ## Setup Active Storage
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails active_storage:install
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails db:migrate
> ## Update picture model
>> #### in app/models/picture.rb add
>>     has_one_attached :file
> ## Posting the Pictures
>> #### in app/views/posts/_form.html.erb replace <%= f.submit "Say", class: "submit-btn" %\> with
>>     <div class="pictures">
>>       <div class="picture-cont template">
>>         <img class="picture">
>>       </div>
>>     </div> 
>>     <div class="controls">
>>       <div class="options">
>>         <div class="option js-pictures-uploader">
>>         <input type="file" multiple
>>           id="picture_files"
>>           name="post[pictures][]"
>>           accept="image/*">
>>         <%= evil_icon "ei-image" %>
>>         </div>
>>       </div>
>>       <div>
>>         <%= f.submit "Say", class: "submit-btn" %>
>>       </div>
>>     </div>
>> #### in app/javascript/css/member/poster.css add
>>     .body-member
>>     .poster {
>>       @apply bg-dark-700;
>>     }
>>     .body-member
>>     .poster form {
>>       @apply w-full;
>>     }
>>     .body-member.dark
>>     .poster form textarea {
>>       @apply bg-dark-700 w-full;
>>       @apply resize-none;
>>       @apply outline-none;
>>     }
>>     .body-member
>>     .poster .submit-btn {
>>       @apply rounded-full p-2 w-full float-right; 
>>       @apply bg-indigo-800 text-white shadow;
>>       color: #828d9f;
>>       cursor: pointer;
>>     }
>>     @screen md{
>>       .body-member
>>       .poster .submit-btn {
>>           @apply w-16;
>>       }
>>     }
>>     .body-member
>>     .poster .submit-btn:hover {
>>       @apply bg-indigo-700 text-white;
>>     }
>>     .body-member
>>     .poster form:focus-within > .submit-btn,
>>     .body-member
>>     .poster form:active >.submit-btn{
>>       @apply bg-indigo-700 text-white;
>>     }
>>     .body-member
>>     .poster .controls {
>>       @apply mt-2;
>>       @apply flex flex-wrap items-center justify-between;
>>     }
>>     .body-member
>>     .poster .controls .options {
>>       @apply block flex-grow flex items-center w-auto;
>>     }
>>     .body-member
>>     .poster .controls .options .option {
>>       @apply text-sm;
>>     }
>>     .body-member
>>     .poster .controls .options .icon {
>>       @aplly rounded-full allign-middle;
>>       height: 31px;
>>       width: 31px;
>>       color: #a0aec0;
>>     }
>>     .body-member
>>     .poster .controls .options .icon:hover {
>>       @apply bg-teal-100 text-dark-800;
>>       @apply cursor-pointer;
>>       transition: all 0.25s ease;
>>     }
>>     .body-member
>>     .poster .controls .options .icon:focus-within {
>>       @apply bg-teal-100 text-dark-800;
>>     }
>>     .body-member
>>     .poster .controls input[type='file'] {
>>       @apply invisible block;
>>       @apply w-0 h-0;
>>     }
>>     .body-member
>>     .poster .pictures {
>>       @apply mt-2;
>>     }
>>     .body-member
>>     .poster .pictures .picture-cont {
>>       @apply inline-block mr-2;
>>     }
>>     .body-member
>>     .poster .pictures .picture-cont.template {
>>       @apply hidden;
>>     }
>>     .body-member
>>     .poster .pictures .picture-cont img {
>>       @apply object-cover;
>>       height: 80px;
>>       width: 80px;
>>     }
>> #### in app/views/posts/_form.html.erb change <%= form_for Post.new, html: { id: form_id } do |f| %\> with
>>     <%= form_with model: Post.new,
>>       id: form_id,
>>       multipart: true do |f| %>
>> #### in app/views/posts/_form.html.erb in <script\>...</script\> change all with
>>     <script type="text/javascript">
>>       var clickHandler = (evt) => {
>>         var formElm = evt.target.closest("form")
>>         var textareaElm = formElm.querySelector("textarea")
>>         if (evt.target && evt.target.classList.contains("icon")){
>>         var parentElm = evt.target.parentElement
>>         var parentClasses = parentElm.classList
>>         if (parentClasses.contains("js-pictures-uploader")) {
>>           var fileElm = parentElm.querySelector("input[type='file']")
>>           fileElm.click()
>>         }
>>         return
>>         } else if (evt.target) {
>>           var parentElm = evt.target.parentElement
>>           var parentClasses = parentElm.classList
>>           if (parentClasses.contains("js-pictures-uploader")){
>>             return
>>           }
>>         }
>>         textareaElm.focus()
>>       }
>>       var revokeImageBlobUrl = (picturesElm) => {
>>         var imgElms = picturesElm.querySelectorAll("img")
>>         for (var i = 0; i < imgElms.length; i++) {
>>           var imgElm = imgElms[i]
>>           var blobUrl = imgElm.getAttribute("src")
>>           if (blobUrl) {
>>             URL.revokeObjectURL(blobUrl)
>>           }
>>         }
>>       }
>>       var fileChangeHandler = (evt) => {
>>         var images = evt.target.files
>>         var formElm = evt.target.closest("form")
>>         var picturesElm = formElm.querySelector(".pictures")
>>         var templateElm = picturesElm.querySelector(".template")
>>         revokeImageBlobUrl(picturesElm)
>>         picturesElm.innerHTML = ''
>>         picturesElm.appendChild(templateElm)
>>         for (var i = 0; i < images.length; i++) {
>>           var image = images[i]
>>           var newPicContainerElm = templateElm.cloneNode(true)
>>           var newImgElm = newPicContainerElm.querySelector("img")
>>           if (!image.type.startsWith("image")) {
>>             continue
>>           }
>>           var imageUrl = URL.createObjectURL(image)
>>           newImgElm.setAttribute("src", imageUrl)
>>           newPicContainerElm.classList.remove("template")
>>           picturesElm.appendChild(newPicContainerElm)
>>         }
>>       }
>>       document.querySelector("#<%= form_id %>")
>>         .addEventListener("click", clickHandler, false)
>>       document.querySelector("#<%= form_id %> input[type='file']")
>>         .addEventListener("change", fileChangeHandler, false)
>>     </script>
> ## Working on the Backend
>> #### in app/controllers/post_controller.rb after :thread_id, add
>>     :pictures => [],
>> #### create a file app/services/post/picture_attacher.rb and add
>>     class Post::PictureAttacher < ApplicationService
>>       attr_reader :post, :blob_arg
>>       private :post, :blob_arg
>>       def initialize(post, blob_arg)
>>         @post = post
>>         @blob_arg = blob_arg
>>       end
>>       def call
>>         if blob_arg.is_a?(ActionDispatch::Http::UploadedFile)
>>         handle_from_file_upload
>>         end
>>       end
>>       private
>>         def handle_from_file_upload
>>         picture = post.pictures.build
>>         picture.file.attach(blob_arg)    
>>         picture.save!
>>         end
>>     end
>> #### in app/services/post/creator.rb before def create_a_status_update add
>>     def pictures
>>       @pictures ||= params.fetch(:pictures, [])
>>       end        
>>       def attach_pictures!
>>       pictures.each do |uploaded_picture|
>>         Post::PictureAttacher.call(post, uploaded_picture)
>>       end
>>       end
>> #### in app/services/post/creator.rb before post.persisted? add
>>     if post.persisted?
>>       attach_pictures!
>>     end
> ## Showing the Pictures
>> #### in app/views/timelines/_line.html.erb after <% show_replies = local_assigns.fetch(:show_replies, false) %\> add
>>     <% pictures = post.pictures.with_attached_file %>
>> #### in app/views/timelines/_line.html.erb before <div class="line flex" data-post-path="<%= post_path(post) %\>"\> add
>>     <div class="picture-modals">
>>       <% pictures.each do |picture| %>
>>         <%= render "layouts/inside_modal",
>>           title: "",
>>           modal_class: "picture_modal_#{picture.id}" do %>
>>           <img src="<%= rails_blob_path(picture.file) %>" >
>>         <% end %>
>>       <% end %>
>>     </div>
>> #### in app/views/timelines/_line.html.erb before <div class="controls"\> add
>>     <div class="pictures">
>>       <% pictures.each do |picture| %>
>>         <a href="#">
>>         <div class="picture js-modal-open"
>>           data-modal-class="picture_modal_<%= picture.id %>">
>>           <img src="<%= rails_blob_path(picture.file) %>">
>>         </div>
>>         </a>
>>       <% end %>
>>     </div>
>> #### in app/javascript/css/member/timeline.css add
>>     .body-member
>>     .timeline .picture-modals .modal-container{
>>       @apply max-w-full;
>>     }
>>     .body-member
>>     .timeline .picture-modals .modal-body{
>>       @apply text-center;
>>     }
>>     .body-member
>>     .timeline .picture-modals img{
>>       @apply inline-block;
>>     }
>>     .body-member
>>     .timeline .line .pictures {
>>       @apply mt-2;
>>     }
>>     .body-member
>>     .timeline .line .picture {
>>       @apply inline-block;
>>     }
>>     .body-member
>>     .timeline .line .picture img {
>>       @apply object-cover mr-2;
>>       height: 100px;
>>       width: 100px;
>>     }
# 06. Places and Queues
> ## Add Vue.js and google maps credentials
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails webpacker:install:vue
>> ####
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bash
>> ####
>>     EDITOR="nano" bin/rails credentials:edit
>> ####
>>     google:
>>         credentials:
>>           map: AIzaSyB1xDZ
> ## Adding index.vue
>> #### create a file app/javascript/components/SightPoster/index.vue and add
>>     <template>
>>       <div id="sight">
>>         <PlaceFinder/>
>>         <div class="block sm:hidden">
>>           <PlaceList/>
>>           <div class="spaced">&nbsp;</div>
>>           <Map/>
>>         </div>
>>         <div class="hidden sm:flex">
>>           <div class="w-2/3">
>>            <Map/>
>>           </div>
>>           <div class="w-1/3">
>>            <PlaceList/>
>>           </div>
>>         </div>
>>       </div>
>>     </template>
>>     <script>
>>     import Map from "./Map"
>>     import PlaceFinder from "./PlaceFinder"
>>     import PlaceList from "./PlaceList"
>>     export default {
>>       components: {
>>         Map,
>>         PlaceFinder,
>>         PlaceList
>>       },
>>     }
>>     </script>
>>     <style scoped>
>>       .spaced {
>>         @apply mt-1 mb-1;
>>         font-size: 0;
>>       }
>>     </style>
>> #### create a file app/javascript/packs/vue_application.js and add
>>     import Vue from 'vue'
>>     import SightPoster from '../components/SightPoster'
>>     import { truncate } from "../lib/filters"
>>     Vue.filter("truncate", truncate)
>>     function renderSight() {
>>       const sightPoster = new Vue({
>>         render: h => h(SightPoster)
>>       }).$mount()
>>       document.querySelector(".js-sight-poster")
>>         .appendChild(sightPoster.$el)
>>     }
>>     document.addEventListener('turbolinks:load', () => {
>>       if (document.querySelector(".js-sight-poster")) {
>>         renderSight()
>>       }
>>     })
>> #### create a file app/javascript/lib/filters.js and add
>>     export function truncate(text, length) {
>>       const clamp = "..."
>>       if (text.length <= length) {
>>         return text
>>       } else {
>>         let subString = text.substr(0, length-1)
>>         let lastSpaceIdx = subString.lastIndexOf(' ')
>>         subString = subString.substr(0, lastSpaceIdx)
>>         return subString + clamp
>>       }
>>     }
>> #### in app/views/layouts/_header.html.erb after <%= javascript_pack_tag 'application' %> add
>>     <%= javascript_pack_tag 'vue_application' %>
>> #### in app/views/posts/_form.html.erb change <%= f.text_area ... "What's happening?" %> with
>>     <div class="poster js-status-poster">
>>       <%= f.text_area :status_text,
>>         required: true,
>>         placeholder: "What's happening?" %>
>>     </div>
>>     <% unless thread %>
>>       <div class="poster js-sight-poster hidden"></div>
>>     <% end %>
> ## Adding Post Switcher
>> #### in app/views/posts/_form.html.erb after <div class="options"\> add
>>     <div class="switch option js-status-poster-switch active">
>>       <%= evil_icon "ei-comment"%>
>>     </div>
>>     <% unless thread %>
>>       <div class="switch option js-sight-poster-switch">
>>         <%= evil_icon "ei-location" %>
>>       </div>
>>     <% end %>
>> #### in app/views/posts/_form.html.erb change var clickHandler = (evt) =\> { ... } with
>>     var clickHandler = (evt) => {
>>       var formElm = evt.target.closest("form")
>>       var textareaElm = formElm.querySelector("textarea")
>>       if (evt.target && evt.target.classList.contains("icon")) {
>>       var parentElm = evt.target.parentElement
>>       var parentClasses = parentElm.classList
>>       if (parentClasses.contains("js-pictures-uploader")) {
>>         var fileElm = parentElm.querySelector("input[type='file']")
>>         fileElm.click()
>>       } else if (parentClasses.contains("js-sight-poster-switch")) {
>>         switchActivePoster(formElm, "Sight")
>>         var submiBtnElm = formElm.querySelector("[type='submit']")
>>         submiBtnElm.value = "Check in"
>>         submiBtnElm.style.width = "7rem"
>>         textareaElm.removeAttribute("required")
>>       } else if (parentClasses.contains("js-status-poster-switch")) {
>>         switchActivePoster(formElm, "Status")
>>         var submiBtnElm = formElm.querySelector("[type='submit']")
>>         submiBtnElm.value = "Say"
>>         submiBtnElm.removeAttribute("style")
>>         textareaElm.setAttribute("required", "required")
>>       }
>>       return
>>       } else if (evt.target) {
>>         var parentElm = evt.target.parentElement
>>         var parentClasses = parentElm.classList
>>         if (parentClasses.contains("js-pictures-uploader")) {
>>             return
>>         }
>>         if (parentElm.closest(".sight-poster")) {
>>             return
>>         }
>>       }
>>       textareaElm.focus()
>>     }
>> #### in app/javascript/css/member/poster.css change .body-member \n .poster .controls .options .option { \n @apply text-sm; \n } with
>>     .body-member
>>     .poster .controls .options .option {
>>       @apply text-sm mr-1;
>>     }
>> #### in app/javascript/css/member/poster.css add
>>     .body-member
>>     .poster .controls .options .active .icon {
>>       @apply bg-teal-200 text-dark-800;
>>     }
> ## Adding PlaceFinder.vue
>> #### create a file app/javascript/components/SightPoster/PlaceFinder.vue and add
>>     <template>
>>       <div class="sight-place-finder">
>>         <input type="text" placeholder="Find place...">
>>       </div>
>>     </template>
>>     <script>
>>       import Vue from "vue"
>>       const Component = Vue.extend({
>>       })
>>       export default Component
>>     </script>
>>     <style scoped>
>>       input {
>>         @apply bg-dark-700 text-xl;
>>         @apply mb-2;
>>         width: 100%;
>>       }
>>     </style>
> ## Adding Map.vue
>> #### create a file app/javascript/components/SightPoster/Map.vue and add
>>     <template>
>>       <div class="sight-map">
>>         <div id="map" ref="map"></div>
>>       </div>
>>     </template>
>>     <script>
>>     import Vue from "vue"
>>     const Component = Vue.extend({
>>       data(){
>>         return {
>>           map: null,
>>           coordinates: {
>>            lat: 35.6804,
>>            lng: 139.7690,
>>           },
>>         }
>>       },
>>       methods: {
>>         redraw() {
>>           const coordinates = this.coordinates
>>           if (!window.google) {
>>            setTimeout(function() {
>>              this.redraw()
>>            }.bind(this), 1000)
>>            return
>>           }
>>           if (coordinates.lat && coordinates.lng) {
>>            this.map = new window.google.maps.Map(
>>              this.$refs["map"], {
>>                center: this.coordinates,
>>                zoom: 18,
>>                disableDefaultUI: true,
>>                zoomControl: true,
>>              }
>>            )
>>            new window.google.maps.Marker({
>>              position: this.coordinates,
>>              map: this.map
>>            })
>>           }
>>         }
>>       },
>>       mounted() {
>>         if (navigator.geolocation) {
>>           navigator.geolocation.getCurrentPosition((pos) => {
>>            const coords = pos.coords
>>            this.coordinates.lat = coords.latitude
>>            this.coordinates.lng = coords.longitude
>>            this.redraw()
>>           })    
>>         }
>>       },
>>     })
>>     export default Component
>>     </script>
>>     
>>     <style scoped>
>>       #map {
>>         height: 150px;
>>       }
>>       @screen sm {
>>         #map {
>>           height: 300px;
>>         }
>>       }
>>     </style>
>> #### in app/views/layouts/_header.html.erb before <%= stylesheet_link_tag 'application', media: 'all' %\> add
>>     <script async defer src="<%= google_map_api_url %>"></script>
>> #### in app.helpers/application_helper.rb add
>>     def google_map_api_url
>>       credentials = Rails.application.credentials
>>       key = credentials.dig(:google, :credentials, :map)
>>       "https://maps.googleapis.com/maps/api/js?key=" + key
>>     end
> ## Adding PlaceList.vue
>> #### create a file app/javascript/components/SightPoster/PlaceList.vue and add
>>     <template>
>>       <div class="places">
>>         <div v-for="place in places"
>>         class="place"
>>         :key="place.id">
>>           <p>{{ place.name | truncate(40) }}</p>
>>         </div>
>>       </div>
>>     </template>
>>     <script>
>>     import Vue from "vue"
>>     const Component = Vue.extend({
>>       data(){
>>         return {
>>           places: [
>>            {
>>              id: "1",
>>              locale: "en",
>>              name: "Restaurant 1 Very Very Very" +
>>                "Very Very Ultimately Very " +
>>                "Very Long Name",
>>              place_type: "restaurant",
>>              coordinates: {lng: 1, lat: 1}
>>            },
>>            {
>>              id: "2",
>>              locale: "en",
>>              name: "Restaurant 2",
>>              place_type: "restaurant",
>>              coordinates: {lng: 1, lat: 1}
>>            }
>>           ]
>>         }
>>       }
>>     })
>>     export default Component
>>     </script>
>>     <style scoped>
>>       .places {
>>         @apply overflow-x-hidden overflow-y-scroll;
>>         height: 8em;
>>         min-height: 8em;
>>         max-height: 8em;
>>       }
>>       .place {
>>         @apply p-2 overflow-hidden;
>>         @apply cursor-pointer;
>>         min-height: 4em;
>>         height: 4em;
>>       }
>>       .place:hover {
>>         @apply bg-dark-600;
>>         @apply transition duration-100 ease-in;
>>       }
>>       @screen sm {
>>         .places {
>>           height: 300px;
>>           min-height: 300px;
>>           max-height: 300px;
>>         }
>>         .place {
>>           @apply ml-2;
>>         }
>>       }
>>     </style>
> ## Centralizing States via the Vuex Store
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/yarn add vuex@^3.1.3
>> #### create a file app/javascript/store/index.js and add
>>     import Vue from "vue"
>>     import Vuex from "vuex"
>>     import actions from "./actions"
>>     import mutations from "./mutations"
>>     Vue.use(Vuex)
>>     const isDev = process.env.NODE_ENV !== "production"
>>     const store = new Vuex.Store({
>>       state: {
>>         error: null,
>>       },
>>       // the only way too change the state
>>       mutations,
>>       // perform async actions
>>       actions,
>>       // value derived from the state
>>       getters: {
>>           hasError: state => state.error ? true : false
>>       },
>>       // raise an error if a state is unlawfully mutated
>>       strict: isDev
>>     })
>>     store.commit("RESET")
>>     export default store
>> #### create a file app/javascript/store/mutations.js and add
>>     const mutations = {
>>       SET_ERROR(state, error){
>>         state.error = error
>>       },
>>       RESET(state){
>>         state.error = null
>>       }
>>     }
>>     export default mutations
>> #### create a file app/javascript/store/actions.js and add
>>     function handleError(commit, error) {
>>       const message = error.message || error.info.error_description
>>       commit('setError', message)
>>     }
>>     const actions = {  
>>     }
>>     export default actions
>> #### in app/javascript/packs/vue_application.js after import Vue from 'vue' add
>>     import store from "../store"
>> #### in app/javascript/packs/vue_application.js after const sightPoster = new Vue({ add
>>     store,
> ## Place Finder and Crawler
>> #### create a file app/services/place/finder.rb and add
>>     class Place::Finder < ApplicationService
>>       attr_reader :keyword, :lat, :lng
>>       private :keyword, :lat, :lng
>>       DISTANCE_RADIUS_IN_METRES = 200_000
>>       def initialize(keyword, lat:, lng:)
>>         @keyword = keyword
>>         @lat = lat
>>         @lng = lng
>>       end
>>       def call
>>         result = sort_by_distance(search_keyword_within_radius)
>>         if result.empty?
>>           result = sort_by_distance(search_by_keyword)
>>         end
>>         result
>>       end
>>       private
>>       def base_point
>>         point = "POINT(#{lng} #{lat})"
>>         @base_point ||= "ST_GeographyFromText('#{point}')"
>>       end
>>       def search_by_keyword
>>         Place.where("name ILIKE ?", "%#{keyword}%")
>>       end
>>       def search_keyword_within_radius
>>         search_by_keyword
>>           .where("ST_DWITHIN(#{base_point}, coordinate,
>>            #{DISTANCE_RADIUS_IN_METRES}, true)")
>>       end
>>       def sort_by_distance(relation)
>>         relation.order(Arel.sql("ST_DISTANCE(#{base_point}, coordinate)"))
>>       end
>>     end
>> #### Reset db
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails db:drop db:create db:migrate
>> #### in Gemfile add
>>     gem 'faraday', '~> 1.3'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>> #### create a file app/services/place/crawler.rb and add
>>     class Place::Crawler < ApplicationService
>>       attr_reader :keyword, :lat, :lng
>>       private :keyword, :lat, :lng
>>       API_KEY = Rails.application.credentials.dig(
>>           :google, :credentials, :map)
>>       ENDPOINT = "https://maps.googleapis.com".freeze
>>       def initialize(keyword, lat:, lng:)
>>         @keyword = keyword
>>         @lat = lat
>>         @lng = lng
>>       end
>>       def call
>>         crawled_places.each do |place_data|
>>           coordinates = place_data["geometry"]["location"]
>>           lat, lng = coordinates["lat"], coordinates["lng"]
>>           next if exists?("en", lng, lat)
>>           Place.create(
>>            name: place_data["name"],
>>            coordinate: geo.point(lng, lat),
>>            locale: "en",
>>            place_type: place_type(place_data["types"])
>>           )
>>         end
>>       rescue Faraday::ConnectionFailed => e
>>         puts e.message
>>       end
>>       private
>>       def connection
>>         @connection ||= Faraday.new(
>>           ENDPOINT,
>>           request: {
>>            timeout: 7.seconds
>>           }
>>         )
>>       end
>>       def crawled_places
>>         @crawled_places ||= begin
>>           response = connection.get do |req|
>>            req.url "/maps/api/place/textsearch/json"
>>            req.params["query"] = keyword
>>            req.params["radius"] = 2000
>>            req.params["language"] = "en"
>>            req.params["location"] = "#{lat},#{lng}"
>>            req.params["key"] = API_KEY
>>           end
>>           response = JSON.parse(response.body)
>>           response["results"]
>>         end
>>       end
>>       def place_type(google_types)
>>         types = Place::PLACE_TYPES.dup
>>         intersect = google_types & types
>>         intersect.first || "other"
>>       end
>>       def geo
>>         @geo ||= RGeo::Geographic::Factory.new(
>>           "Spherical",
>>           has_z_coordinate: true,
>>           srid: 4326,
>>         )
>>       end
>>       def exists?(locale, lng, lat)
>>         point = geo.point(lng, lat)
>>         place = Place.where(
>>           coordinate: point,
>>           locale: "en",
>>         ).exists?
>>       end
>>     end
> ## Place controller API
>> #### in Gemfile add
>>     gem 'active_model_serializers', '~> 0.10.12'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller Api::V1::PlacesController --no-assets
>> #### in app/controllers/api/v1/places_controller.rb add
>>     def index
>>       keyword = params.fetch(:keyword)
>>       lat = params.fetch(:lat)
>>       lng = params.fetch(:lng)
>>       Place::Crawler.call(keyword, lat: lat, lng: lng)
>>       render json: Place::Finder.call(keyword, lat: lat, lng: lng)
>>     end
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g serializer Place
>> #### in app/serializers/place_serialize.rb change all
>>     attributes :id,
>>       :locale,
>>       :name,
>>       :place_type,
>>       :coordinates
>>     def coordinates
>>       coordinate = object.coordinate
>>       {
>>         lng: coordinate.longitude,
>>         lat: coordinate.latitude,
>>       }
>>     end
>> #### in config/routes.rb add
>>     namespace :api do
>>       namespace :v1 do
>>         resources :places, only: [:index]
>>       end
>>     end
> ## Wiring Things Up
>> #### in app/javascript/store/mutation.js before RESET(state){ add
>>     SET_COORDINATES(state, [lng, lat]){
>>       state.coordinates.lng = lng
>>       state.coordinates.lat = lat
>>     },
>>     SET_SIGHT_KEYWORD(state, kw){
>>       state.sight.keyword = kw
>>     },
>>     SET_SIGHT_PLACES(state, places){
>>       state.sight.places = places
>>     },
>>     SET_SIGHT_SELECTED_PLACE(state, place){
>>       state.sight.selectedPlace = place
>>     },
>> #### in app/javascript/store/mutation.js after state.error = null add
>>     state.coordinates = {
>>       lat: null,
>>       lng: null,
>>     }
>>     state.sight = {
>>       keyword: "",
>>       places: [],
>>       selectedPlace: null,
>>     }
>> #### in app/javascript/components/SightPoster/PlaceFinder.vue after <input type="text" add
>>     v-model="keyword"
>> #### in app/javascript/components/SightPoster/PlaceFinder.vue inside const Component = Vue.extend({ ... }) add
>>     computed: {
>>       keyword: {
>>         get() {
>>           return this.$store.state.sight.keyword
>>         },
>>         set(value){
>>           this.$store.commit(
>>             "SET_SIGHT_KEYWORD",
>>             value,
>>           )
>>         }
>>       }
>>     },
>> #### in app/javascript/store/index.js after state: { \n error: null, add
>>     coordinates: null,
>>     sight: null,
>> #### in app/javascript/store/index.js change store.commit("RESET") with
>>     function resetStore() {
>>       store.commit("RESET")
>>       if (navigator.geolocation) {
>>         navigator.geolocation.getCurrentPosition((pos) => {
>>           store.commit("SET_COORDINATES",
>>           [pos.coords.longitude, pos.coords.latitude])
>>         })
>>       }
>>     }
>>     resetStore()
>> #### in app/javascript/components/SightPoster/Map.vue change mounted() { ... }, with
>>     mounted() {
>>       this.unsubscribe = this.$store.subscribe((mutation, state) => {
>>         if (mutation.type === "SET_COORDINATES") {
>>           this.coordinates.lat = this.$store.state.coordinates.lat
>>           this.coordinates.lng = this.$store.state.coordinates.lng
>>           this.redraw()
>>         } else if (mutation.type == "SET_SIGHT_SELECTED_PLACE") {
>>           const selectedPlace = this.$store.state.sight.selectedPlace
>>           const placeCoords = selectedPlace.coordinates
>>           this.coordinates.lat = placeCoords.lat
>>           this.coordinates.lng = placeCoords.lng
>>           this.redraw()
>>         }
>>       })
>>       this.redraw()
>>     },
>>     beforeDestroy(){
>>       this.unsubscribe()
>>     },
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/yarn add lodash@4.17.15
>> #### in app/javascript/components/SightPoster/PlaceFinder.vue after v-model="keyword" add
>>     v-on:keyup="findPlace"
>> #### in app/javascript/components/SightPoster/PlaceFinder.vue after import Vue from "vue" add
>>     import debounce from "lodash/debounce"
>> #### in app/javascript/components/SightPoster/PlaceFinder.vue after computed: { ... }, add
>>     methods: {
>>       findPlace: debounce(function() {
>>         this.$store.dispatch("findPlace")
>>       },300)
>>     }
>> #### in app/javascript/store/actions.js inside const actions = { } add
>>     async findPlace({ commit, state }) {
>>       try {
>>         const url = new URL("/api/v1/places", window.location.origin)
>>         url.searchParams.append("keyword", state.sight.keyword)
>>         url.searchParams.append("lat", state.coordinates.lat)
>>         url.searchParams.append("lng", state.coordinates.lng)
>>         const performSearch = async (isRetried) => {
>>           let response = await fetch(url)
>>           let data = await response.json()
>>           if (data.length === 0 && !isRetried) {
>>            setTimeout(() => { performSearch(true) }, 5000)
>>           } else {
>>            commit("SET_SIGHT_PLACES", data)
>>           }
>>         }
>>         await performSearch(false)
>>       } catch (error) {
>>         handleError(commit, error)
>>       }
>>     }
>> #### in app/javascript/components/SightPoster/PlaceList.vue inside <template\>...</template\> change all
>>     <div class="places">
>>       <div v-for="place in sight.places"
>>       class="place"
>>       @click="setPlace(place)"
>>       :class="isSelected(place)"
>>       :key="place.id">
>>         <p>{{ place.name | truncate(40) }}</p>
>>       </div>
>>     </div>
>> #### in app/javascript/components/SightPoster/PlaceList.vue inside <script\> ... </script\> change all
>>     import Vue from "vue"
>>     import { mapState } from "vuex"
>>     const Component = Vue.extend({
>>       computed: {
>>         ...mapState(["sight"]),
>>       },
>>       methods: {
>>         setPlace(place) {
>>           this.$store.commit("SET_SIGHT_SELECTED_PLACE",
>>           place)
>>         },
>>         isSelected(place) {
>>           const placeId = place.id
>>           const selectedPlace = this.sight.selectedPlace
>>           if ( selectedPlace && selectedPlace.id === placeId ) {
>>               return "selected"
>>           }
>>         }
>>       }
>>     })
>>     export default Component
>> #### in app/javascript/components/SightPoster/PlaceList.vue before .place:hover { add
>>     .place.selected {
>>       @apply bg-indigo-800;
>>     }
>>     .place.selected:hover{
>>       @apply bg-indigo-700;
>>     }
>> #### in app/models/post.rb add
>>     attr_accessor :sight_place_id
>> #### in app/controllers/post_controller.rb in def permitted_params add
>>     :sight_place_id,
>> #### in app/services/post/creator.rb after when "Status" then create_a_status_update add
>>     when "Sight" then create_a_sight_update
>> #### in app/services/post/creator.rb inside private add
>>     def place
>>       @place ||= begin
>>         place = Place.find(params[:sight_place_id])
>>       end
>>     end
>>     def create_a_sight_update
>>       sight = Sight.new(
>>         place: place,
>>         activity_type: Sight::CHECKIN
>>       )
>>       post.postable = sight
>>       post.user = creator
>>       post.thread = thread
>>       post.save
>>       if post.persisted?
>>         attach_pictures!
>>       end
>>       post.persisted?
>>     end
>> #### in app/javascript/components/SightPoster/index.vue after <div id="sight"\> add
>>     <input type="hidden" name="post[sight_place_id" :value="selectedPlace.id">
>> #### in app/javascript/components/SightPoster/index.vue in export default {...} after components: { ... }, add
>>     computed:{
>>         selectedPlace(){
>>             return this.$store.state.sight.selectedPlace || {}
>>         }
>>     }
> ## Crawling in the Background
>> #### in Gemfile add
>>     gem 'delayed_job_active_record', '~> 4.1', '>= 4.1.5'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g delayed_job:active_record
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails db:migrate
>> #### in config/application.rb add
>>     config.active_job.queue_adapter = :delayed_job
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g job PlaceCrawler
>> #### in app/jobs/place_crawler_job.rb change def perform(*args) ... end with
>>     def perform(name, lat:, lng:)
>>       Place::Crawler.call(name, lat: lat, lng: lng)
>>     end
>> #### in app/controllers/ap1/v1/places_controller.rb change Place::Crawler.call(keyword, lat: lat, lng: lng) with
>>     PlaceCrawlerJob.perform_later(keyword, lat: lat, lng: lng)
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails jobs:work
>> #### in docker-compose.yml
>> #### - in web_infinumnetwork: \n environment: add
>>     - DELAYED_JOB_HOST=delayed_job_infinumnetwork
>> #### - before database_infinumnetwork: add
>>     delayed_job_infinumnetwork:
>>         build:
>>           context: .
>>           args:
>>             USER_ID: "${USER_ID:-1000}"
>>             GROUP_ID: "${GROUP_ID:-1000}"
>>         command: ./bin/rails jobs:work
>>         volumes: 
>>           - ./infinumnetwork:/opt/app
>>           - gem_cache_infinumnetwork:/gems
>>         env_file: 
>>           - .env/development/database_infinumnetwork
>>           - .env/development/web_infinumnetwork
>>         environment: 
>>           - DELAYED_JOB_HOST=0.0.0.0
# 07. Friendship
> ## The Settings Page
>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller Settings::Users show update --no-assets --no-test-framework
>> #### in config/routes.rb change get 'users/show' \n get 'users/update' with
>>     resource :user, only: [:show, :update]
>> #### rename app/helpers/timeline_helper.rb to app/helpers/page_type_helper.rb and change module TimelinesHelper with
>>     module PageTypeHelper
>> #### in app/helpers/page_type_helper.rb add
>>     def on_settings?
>>       controller_path.start_with? "settings"
>>     end
>> #### in app/views/layouts/members/_navbar.html.erb inside <div class="text-sm flex-grow"\> ... </div\> add
>>     <%= link_to settings_user_path, 
>>       class: "linked-icon #{"active" if on_settings?}" do %>
>>       <%= evil_icon "ei-gear" %>
>>     <% end %>
>> #### in app/views/settings/users/show.html.erb change all
>>     <div class="settings">
>>       <div class="setting-form">
>>         <%= form_with model: current_user,
>>         url: settings_user_path,
>>         method: :patch do |f| %>
>>         <div class="field">
>>           <%= f.label :username %>
>>           <%= f.text_field :username %>
>>         </div>
>>         <div class="field">
>>           <%= f.label :first_name %>
>>           <%= f.text_field :first_name %>
>>         </div>
>>         <div class="field">
>>           <%= f.label :last_name %>
>>           <%= f.text_field :last_name %>
>>         </div>
>>         <div class="field">
>>           <%= f.label :is_public, "Public account?" %>
>>           <div class="checkbox-unit">
>>            <%= f.check_box :is_public %>
>>            <span class="help-text">
>>              Allow everyone, including those who don't follow me,
>>              to discover my updates.
>>            </span>
>>           </div>
>>         </div>
>>         <div>
>>           <%= f.submit "Update", class: "submit-btn" %>
>>         </div>
>>         <% end %>
>>       </div>
>>     </div>
>> #### create a file app/javascript/css/member/settings.css and add
>>     .settings {
>>       @apply p-3;
>>       @apply bg-dark-700;
>>     }
>>     .settings
>>     .setting-form .field{
>>       @apply p-2 pt-0 rounded;
>>       @apply bg-dark-700 text-dark-600;
>>       @apply border-b border-solid border-dark-700;
>>       @apply mb-1;
>>     }
>>     .settings
>>     .setting-form label{
>>       @apply w-full inline-block;
>>       @apply text-sm;
>>       color: #5c5c5c;
>>     }
>>     .settings
>>     .setting-form .field input[type="text"]{
>>       @apply bg-dark-700;
>>       @apply w-full outline-none;
>>       color: #a0aec0;
>>     }
>>     .settings
>>     .setting-form .field:focus-within,
>>     .settings
>>     .setting-form .field:focus-within input[type="text"]{
>>       @apply bg-dark-600;
>>     }
>>     .settings
>>     .setting-form .field:focus-within{
>>       @apply border-b border-solid border-teal-200;
>>     }
>>     .settings
>>     .setting-form .field:focus-within label{
>>       color: #a0aec0;
>>     }
>>     .settings
>>     .setting-form .help-text{
>>       @apply text-sm;
>>       color: #a0aec0;
>>     }
>>     .settings
>>     .setting-form .field .checkbox-unit {
>>       @apply flex flex-wrap items-center;
>>     }
>>     .settings
>>     .setting-form .field .checkbox-unit .help-text{
>>       @apply pl-1;
>>     }
>>     .settings .submit-btn {
>>       @apply rounded-full p-2 w-full;
>>       @apply bg-indigo-800 text-white shadow;
>>       @apply mt-4 mb-2;
>>       color: #828d9f;
>>       cursor: pointer;
>>     }
>>     .settings 
>>     .submit-btn:hover {
>>       @apply bg-indigo-700 text-white;
>>     }
>> #### in app/javascript/css/member.css add
>>     @import "member/settings";
>> #### in app/controllers/settings/users_controller.rb change def update ... end with
>>     current_user.assign_attributes permitted_params
>>     changes = current_user.changes
>>     if changes.any?
>>       if current_user.save
>>         flash[:notice] = "Profile's settings updated"
>>       else 
>>         flash[:alert] = "Unablet to update the profile settings"
>>       end
>>     end
>>     redirect_to settings_user_path
>> #### in app/controllers/settings/users_controller.rb add
>>     private
>>       def permitted_params
>>         params.require(:user).permit(
>>           :username,
>>           :first_name,
>>           :last_name,
>>           :is_public,
>>         )
>>       end
> ## Respect Privacy Through Authorization
>> #### in Gemfile add
>>     gem 'bali', '~> 6.0', '>= 6.0.1'
>> #### 
>>     docker-compose exec web_infinumnetwork bundle
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g rules user
>> #### in app/rules/user_rules.rb add
>>     can :see_timeline do |user, current_user|
>>       user.is_public? ||
>>         user == current_user ||
>>         user.followers.include?(current_user)
>>     end
>> #### in app/views/timelines/show.html.erb change all
>>     <% if can? current_user, :see_timeline, @visited_user %>
>>         <%= render "timelines/all" %>
>>     <% else %>
>>         <p style="text-align: center">These posts are protected</p>
>>     <% end %>
>> #### in app/controllers/timelines_controller.rb change inside def show ... end with
>>     @visited_user = User.find_by_username!(params[:username])
>>       @posts = @visited_user
>>         .posts
>>         .not_reply
>>         .order("created_at DESC")
>> #### in app/models/user.rb in the beginning add
>>     extract_roles_from :role
>> #### in app/models/user.rb after def login ... end add
>>     def role
>>       username == "alex" ? :admin : :member
>>     end
>> #### in app/rules/user_rules.rb add
>>     role :admin do
>>       can :see_timeline
>>     end
> ## Follow requests Front End
>> #### create a file app/views/timelines/_profile_header.html.erb and add
>>     <div class="profile-header">
>>       <div class="card">
>>         <div class="picture-container">
>>           <%= image_tag user.profile_picture_url %>
>>         </div>
>>         <div class="content">
>>           <p class="username">@<%= user.username %></p>
>>           <p class="name"><%= user.name %></p>
>>         </div>
>>         <%= render "bonds/bonding_buttons", user: user %>
>>       </div>
>>       <div class="stats">
>>         <%= render "timelines/profile_stat", 
>>         count: user.posts.count,
>>         counter: "posts",
>>         is_active: true %>
>>         <%= render "timelines/profile_stat",
>>         count: user.followers.count,
>>         counter: "followers" %>
>>         <%= render "timelines/profile_stat",
>>         count: user.followings.count,
>>         counter: "following" %>
>>       </div>
>>     </div>
>> #### create a file app/views/timelines/_profile_stat.html.erb and add
>>     <% is_active = local_assigns.fetch(:is_active, false) %>
>>     <%= link_to "#", class: "stat #{"active" if is_active}" do %>
>>       <p class="count"><%= count %></p>
>>       <p class="counter"><%= counter %></p>
>>     <% end %>
>> #### create a file app/views/bonds/_bonding_buttons.html.erb and add
>>     <div class="bonding-buttons">
>>       <% if can? :follow, user %>
>>         <%= link_to "#", method: :post do %>
>>           <%= evil_icon "ei-plus", class: "green" %>
>>         <% end %>
>>       <% end %>
>>       <% if can? :unfollow, user %>
>>         <%= link_to "#", method: :post do %>
>>           <%= evil_icon "ei-minus", class: "red" %>
>>         <% end %>
>>       <% end %>
>>     </div>
>> #### in app/rules/user_rules.rb add
>>     can :follow do |user, current_user|
>>       user != current_user &&
>>         !user.followers.include?(current_user) &&
>>         !user.inward_bonds.where(
>>           user: current_user,
>>           state: Bond::REQUESTING
>>         ).exists?
>>     end
>>     can :unfollow do |user, current_user|
>>       user != current_user &&
>>         current_user.bonds.where(
>>           friend: user,
>>           state: [Bond::REQUESTING, Bond::FOLLOWING]
>>         ).exists?
>>     end
>> #### in app/views/timelines/show.html.erb in the beginning add
>>     <%= render "timelines/profile_header", user: @visited_user %>
>>     <% if on_self? %>
>>       <%= render "posts/form" %>
>>     <% end %>
>> #### in app/javascript/css/tailwind.js  after dark: { \n "400": "#8a8a8a", add
>>     "500": "#4f4f4f",
>> #### in app/javascript/css/member.css add
>>     @import "member/profile_header";
>>     @import "member/bonding_buttons";
>> #### create a file app/javascript/css/member/profile_header.css and add
>>     .body-member
>>     .profile-header {
>>       @apply mb-8;
>>     }
>>     .body-member
>>     .profile-header .card {
>>       @apply flex; 
>>     }
>>     .body-member
>>     .profile-header .picture-container img {
>>       @apply rounded-full;
>>       height: 64px;
>>       width: 64px;
>>     }
>>     .body-member
>>     .profile-header .content {
>>       @apply ml-4 flex-grow;
>>     }
>>     .body-member
>>     .profile-header .content .username,
>>     .body-member
>>     .profile-header .content .name {
>>       @apply leading-none;
>>     }
>>     .body-member
>>     .profile-header .content .username {
>>       @apply text-4xl;
>>     }
>>     .body-member
>>     .profile-header .content .name {
>>       @apply pt-2;
>>     }
>>     .body-member
>>     .profile-header .stats {
>>       @apply flex flex-wrap;
>>       @apply mt-4;
>>     }
>>     .body-member
>>     .profile-header .stats .stat {
>>       @apply w-1/3;
>>       @apply pt-3 pb-3;
>>       @apply border-dark-600 border-b border-b-4 border-solid;
>>       @apply bg-dark-600;
>>     }
>>     .body-member
>>     .profile-header .stats .stat:hover {
>>       @apply bg-dark-500 border-dark-500;
>>     }
>>     .body-member
>>     .profile-header .stats p {
>>       @apply leading-none text-center;
>>     }
>>     .body-member
>>     .profile-header .stats p.count {
>>       @apply text-gray-300 font-extrabold;
>>     }
>>     .body-member
>>     .profile-header .stats p.counter {
>>       @apply text-gray-400;
>>     }
>>     .body-member
>>     .profile-header .stats .stat.active {
>>       @apply bg-dark-700 border-teal-200;
>>     }
>>     .body-member
>>     .profile-header .stats .stat.active:hover {
>>       @apply bg-dark-500;
>>     }
>> #### create a file app/javascript/css/member/bonding_buttons.css and add
>>     .body-member
>>     .bonding-buttons {
>>       @apply self-center;
>>     }
>>     .body-member
>>     .bonding-buttons, 
>>     .body-member
>>     .bonding-buttons .icon {
>>       height: 42px;
>>       width: 42px;
>>     }
>>     .body-member
>>     .bonding-buttons .icon {
>>       @apply rounded-full;
>>       color: #98a6b7;
>>     }
>>     .body-member
>>     .bonding-buttons .green.icon:hover {
>>       @apply text-teal-200;
>>       @apply bg-teal-800;
>>     }
>>     .body-member
>>     .bonding-buttons .red.icon:hover {
>>       @apply text-red-200;
>>       @apply bg-red-800;
>>     }
> ## Processing Follow Requests
>> #### in app/helpers/application_helper.rb add
>>     def visited_user
>>       @visited_user ||= begin
>>         username = params.fetch(:username)
>>         User.find_by_username!(username)
>>       end
>>     end
>> #### 
>>     docker-compose exec --user "$(id -u):$(id -g)" web_infinumnetwork bin/rails g controller Bonds --no-helper --no-assets --no-test-framework
>> #### in app/controllers/bonds_controller.rb add
>>     def follow
>>       unless can? :follow, visited_user
>>         return redirect_to timeline_path(visited_user)
>>       end
>>       bond = Bond::Follower.call(
>>         current_user,
>>         visited_user,
>>       )
>>       if bond.requesting?
>>         flash[:notice] = "A follow request has been sent to " +
>>           "@#{visited_user.username} and is pending their approval."
>>       end
>>       redirect_to timeline_path(visited_user)
>>     end
>> #### create a file app/services/ bond/follower.rb and add
>>     class Bond::Follower < ApplicationService
>>       attr_reader :requester, :target_user
>>       private :requester, :target_user
>>       def initialize(requester, target_user)
>>         @requester = requester
>>         @target_user = target_user
>>       end
>>       def call
>>         bond = requester.bonds.build(
>>           friend: target_user,
>>           state: bond_state
>>         )
>>         bond.save!
>>         bond
>>       end
>>       private
>>       def bond_state
>>         case target_user.is_public?
>>         when true then Bond::FOLLOWING
>>         when false then Bond::REQUESTING     
>>         end
>>       end
>>     end
>> #### in app/views/bonds/_bonding_buttons.rb inside <% if can? :follow, user %\> ... <% end %\> change link_to "#" with
>>     link_to follow_bond_path(user)
>> #### in config/routes.rb inside authenticate :user do ... end add
>>     resources :bonds, param: :username do
>>       member do
>>         post :follow
>>       end
>>     end
>> #### in config/routes.rb move namespace :settings do .. end and namespace :api do ... end inside authenticate :user do ... end
> ## Unfollowing
>> #### in config/routes.rb inside resources :bonds, param: :username do \n member do \n ... \n end \n end  add
>>     post :unfollow
>> #### in app/controllers/bonds_controller.rb add
>>     def unfollow
>>       unless can? :unfollow, visited_user
>>         return redirect_to timeline_path(visited_user)
>>       end
>>       bond = Bond::Unfollower.call(
>>         current_user,
>>         visited_user,
>>       )
>>       redirect_to timeline_path(visited_user)
>>     end
>> #### create a file app/services/bond/unfollower.rb and add
>>     class Bond::Unfollower < ApplicationService
>>       attr_reader :requester, :target_user
>>       private :requester, :target_user
>>     
>>       def initialize(requester, target_user)
>>         @requester = requester
>>         @target_user = target_user
>>       end
>>     
>>       def call
>>         bond = requester.bonds.where(friend: target_user).first
>>         return unless bond
>>     
>>         bond.destroy!
>>       end
>>     end
>> #### in app/views/bonds/_bonding_buttons.rb inside <% if can? :unfollow, user %\> ... <% end %\> change link_to "#" with
>>     link_to unfollow_bond_path(user)
> ## Accepting and Rejecting Requests
>> #### in config/routes.rb inside resources :bonds, param: :username do \n member do \n ... \n end \n end  add
>>     get :followers
>>     get :following
>> #### create a file app/views/bond/followers.html.erb and add
>>     <%= render "timelines/profile_header", user: visited_user %>
>>     <%= render "bonds/users_list", users: @bonded_users %>
>> #### create a file app/views/bond/following.html.erb and add
>>     <%= render "timelines/profile_header", user: visited_user %>
>>     <%= render "bonds/users_list", 
>>       users: @bonded_users do |each_user| %>
>>       <%= render "bonds/bonding_buttons", user: each_user %>
>>     <% end %>
>> #### create a file app/views/bond/_users_list.html.erb and add
>>     <div class="users-list">
>>       <% users.each do |user| %>
>>         <div class="user">
>>           <%= link_to timeline_path(user), class: "profile-link" do %>
>>            <div class="picture-container">
>>              <%= image_tag user.profile_picture_url %>
>>            </div>
>>            <div class="content">
>>              <div class="identity">
>>                <p class="name"><%= user.name %></p>
>>                <p class="username">@<%= user.username %></p>
>>              </div>
>>            </div>
>>           <% end %>
>>           <%= yield user %>
>>         </div>
>>       <% end %>
>>     </div>
>> #### in app/controllers/bonds_controller.rb add
>>     def followers
>>       @bonded_users = visited_user.followers
>>     end
>>     def following
>>       @bonded_users = visited_user.followings
>>     end
>> #### create a file app/javascript/css/member/users_list.css and add
>>     .body-member
>>     .users-list .user {
>>       @apply flex;
>>     }
>>     .body-member
>>     .users-list .user {
>>       @apply flex;
>>       @apply bg-dark-700;
>>       @apply mb-2 pt-2 pb-2 pr-4 pl-4;
>>     }
>>     .body-member
>>     .users-list .user:hover {
>>       @apply bg-dark-600;
>>       @apply transition duration-100 ease-in;
>>     }
>>     .body-member
>>     .users-list .user a.profile-link {
>>       @apply flex flex-grow;
>>     }
>>     .body-member
>>     .users-list .picture-container,
>>     .body-member
>>     .users-list .content {
>>       @apply self-center;
>>     }
>>     .body-member
>>     .users-list .picture-container img {
>>       @apply rounded-full;
>>       height: 32px;
>>       width: 32px;
>>     }
>>     .body-member
>>     .users-list .content {
>>       @apply ml-4 flex-grow;
>>     }
>>     .body-member
>>     .users-list .content .username,
>>     .body-member
>>     .users-list .content .name {
>>       @apply leading-5;
>>     }
>>     .body-member
>>     .users-list .content .username {
>>       @apply text-white;
>>     }
>>     .body-member
>>     .users-list .content .name {
>>       @apply text-gray-400;
>>     }
>> #### in app/javascript/css/member.css add
>>     @import "member/users_list";
>> #### in app/views/timelines/_profile_header.html.erb change is_active: true with
>>     is_active: on_timeline?,
>>     link_to: timeline_path(user)
>> #### in app/views/timelines/_profile_header.html.erb after counter: "followers" add
>>     ,
>>     is_active: on_follower_list?,
>>     link_to: followers_bond_path(user)
>> #### in app/views/timelines/_profile_header.html.erb after counter: "following" add
>>     , 
>>     is_active: on_following_list?,
>>     link_to: following_bond_path(user)
>> #### in app/views/timelines/_profile_stat.html.erb change "#" with
>>     link_to
>> #### in app/helpers/page_type_helper.rb add
>>     def on_following_list?
>>       controller_path == "bonds" &&
>>         action_name == "following"
>>     end
>>     def on_follower_list?
>>       controller_path == "bonds" &&
>>         action_name == "followers"
>>     end
>> #### in app/rules/user_rule.rb inside role :admin do ... end add
>>     can :see_follower_requests
>> #### in app/rules/user_rule.rb add
>>     can :see_follower_requests do |user, current_user|
>>       user == current_user &&
>>         user.inward_bonds.where(state: Bond::REQUESTING).any?
>>     end
>> #### in config/routes.rb inside resources :bonds, param: :username do \n member do \n ... \n end \n end  add
>>     post :accept
>>     post :reject
>> #### create a file app/services/bond/acceptor.rb and add
>>     class Bond::Acceptor < ApplicationService
>>       attr_reader :requester, :target_user
>>       private :requester, :target_user
>>       def initialize(requester, target_user)
>>         @requester = requester
>>         @target_user = target_user
>>       end
>>       def call
>>         bond = requester.bonds.where(friend: target_user).first
>>         bond.state = Bond::FOLLOWING
>>         bond.save!
>>       end
>>     end
>> #### create a file app/services/bond/rejector.rb and add
>>     class Bond::Rejector < ApplicationService
>>       attr_reader :requester, :target_user
>>       private :requester, :target_user
>>       def initialize(requester, target_user)
>>         @requester = requester
>>         @target_user = target_user
>>       end
>>       def call
>>         requester.bonds.where(friend: target_user).destroy_all
>>       end
>>     end
>> #### in app/controllers/bonds_controller.rb add
>>     def accept
>>       Bond::Acceptor.call(visited_user, current_user)
>>       redirect_to timeline_path(current_user)
>>     end
>>     
>>     def reject
>>       Bond::Rejector.call(visited_user, current_user)
>>       redirect_to timeline_path(current_user)
>>     end
>> #### in app/views/bonds/followers.html.erb after <%= render "timelines/profile_header", user: visited_user %\> add
>>     <% if can? :see_follower_requests, visited_user %>
>>       <%= render "bonds/users_list",
>>         users: visited_user.inward_bonds.requesting
>>         .map(&:user) do |user| %>
>>         <%= link_to accept_bond_path(user), method: :post do %>
>>           <div class="bonding-buttons">
>>            <%= evil_icon "ei-check", class: "green" %>
>>           </div>
>>         <% end %>
>>         <%= link_to reject_bond_path(user), method: :post do %>
>>           <div class="bonding-buttons">
>>            <%= evil_icon "ei-close-o", class: "red" %>
>>           </div>
>>         <% end %>
>>       <% end %>
>>     <% end %>
>> #### in app/views/timelines/_profile_header.html.erb change count: user.followers.count, with
>>     "#{"*" if can? :see_follower_requests, user}",