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