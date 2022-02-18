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