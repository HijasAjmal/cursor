# Creating a Simple Rails Application

A step-by-step guide to building a basic Ruby on Rails web application.

## Prerequisites

- **Ruby** 3.1+ — install via [rbenv](https://github.com/rbenv/rbenv) or [asdf](https://asdf-vm.com)
- **Bundler** — `gem install bundler`
- **Rails** 7+ — `gem install rails`
- **Node.js** 18+ and **Yarn** (for asset pipeline)
- **SQLite3** (default database for development)

Verify your setup:

```bash
ruby -v
rails -v
node -v
sqlite3 --version
```

## 1. Generate a New Rails App

```bash
rails new myapp
cd myapp
```

This creates the full project structure including configuration, database setup, and a default `Gemfile`.

To use a specific database (e.g. PostgreSQL):

```bash
rails new myapp --database=postgresql
```

## 2. Project Structure Overview

```
myapp/
├── app/
│   ├── controllers/    # Request handling logic
│   ├── models/         # Data and business logic
│   ├── views/          # HTML templates (ERB by default)
│   ├── assets/         # Stylesheets, images
│   └── helpers/        # View helper methods
├── config/
│   ├── routes.rb       # URL routing definitions
│   └── database.yml    # Database configuration
├── db/
│   ├── migrate/        # Database migration files
│   └── seeds.rb        # Seed data for development
├── test/               # Test files
├── Gemfile             # Ruby dependencies
└── Rakefile            # Task runner definitions
```

## 3. Start the Development Server

```bash
bin/rails server
```

Visit [http://localhost:3000](http://localhost:3000) to see the Rails welcome page.

## 4. Generate a Resource

Create a full CRUD resource for `Article` with a title and body:

```bash
bin/rails generate scaffold Article title:string body:text
```

This generates:

- A database migration in `db/migrate/`
- A model (`app/models/article.rb`)
- A controller with all CRUD actions (`app/controllers/articles_controller.rb`)
- Views for index, show, new, edit (`app/views/articles/`)
- Routes in `config/routes.rb`
- Test files

## 5. Run the Database Migration

```bash
bin/rails db:migrate
```

This creates the `articles` table in your SQLite database.

## 6. Set the Root Route

Edit `config/routes.rb` to make the articles index your homepage:

```ruby
Rails.application.routes.draw do
  resources :articles
  root "articles#index"
end
```

## 7. Verify Routes

```bash
bin/rails routes
```

You should see routes like:

```
     Prefix Verb   URI Pattern                Controller#Action
   articles GET    /articles(.:format)        articles#index
            POST   /articles(.:format)        articles#create
 new_article GET   /articles/new(.:format)    articles#new
edit_article GET   /articles/:id/edit(.:format) articles#edit
    article GET    /articles/:id(.:format)    articles#show
            PATCH  /articles/:id(.:format)    articles#update
            DELETE /articles/:id(.:format)    articles#destroy
       root GET    /                          articles#index
```

## 8. Add a Model Validation

Edit `app/models/article.rb`:

```ruby
class Article < ApplicationRecord
  validates :title, presence: true, length: { minimum: 3 }
  validates :body, presence: true
end
```

## 9. Seed Sample Data

Edit `db/seeds.rb`:

```ruby
Article.create!(title: "Hello Rails", body: "This is my first article.")
Article.create!(title: "Getting Started", body: "Rails makes web development fast and enjoyable.")
```

Run:

```bash
bin/rails db:seed
```

## 10. Run Tests

```bash
bin/rails test
```

## 11. Open the Rails Console

Interact with your data from the command line:

```bash
bin/rails console
```

```ruby
Article.all
Article.create(title: "From Console", body: "Created via rails console.")
Article.count
```

## 12. Adding a Second Model with Associations

Generate a `Comment` model that belongs to an article:

```bash
bin/rails generate model Comment article:references author:string body:text
bin/rails db:migrate
```

Set up the association in `app/models/article.rb`:

```ruby
class Article < ApplicationRecord
  has_many :comments, dependent: :destroy

  validates :title, presence: true, length: { minimum: 3 }
  validates :body, presence: true
end
```

And in `app/models/comment.rb`:

```ruby
class Comment < ApplicationRecord
  belongs_to :article

  validates :author, presence: true
  validates :body, presence: true
end
```

## Common Commands Reference

| Command | Description |
|---------|-------------|
| `bin/rails server` | Start the development server |
| `bin/rails console` | Open an interactive Ruby session with your app loaded |
| `bin/rails db:migrate` | Run pending database migrations |
| `bin/rails db:rollback` | Undo the last migration |
| `bin/rails db:seed` | Load seed data |
| `bin/rails routes` | List all defined routes |
| `bin/rails test` | Run the test suite |
| `bin/rails generate scaffold <Name> <fields>` | Generate a full CRUD resource |
| `bin/rails generate model <Name> <fields>` | Generate a model and migration |
| `bin/rails generate controller <Name> <actions>` | Generate a controller with specified actions |
| `bin/rails db:reset` | Drop, recreate, migrate, and seed the database |
| `bundle install` | Install gem dependencies |

## Further Reading

- [Rails Guides — Getting Started](https://guides.rubyonrails.org/getting_started.html)
- [Rails API Documentation](https://api.rubyonrails.org/)
- [Ruby on Rails Tutorial by Michael Hartl](https://www.railstutorial.org/)
