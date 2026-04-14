# CLAUDE.md — Treebook Codebase Guide

This file documents the structure, conventions, and workflows for the Treebook Rails application. It is intended to orient AI assistants (and new developers) working in this codebase.

---

## Project Overview

**Treebook** is a Ruby on Rails 3.2 social networking application. Its core feature is status updates — users register, sign in, and post short messages visible to everyone.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Ruby |
| Framework | Rails 3.2.18 |
| Database | SQLite 3 (all environments) |
| Authentication | Devise 3.4.1 |
| Frontend CSS | Bootstrap (vendored) |
| Frontend JS | jQuery + CoffeeScript |
| Asset Pipeline | Sprockets (via sass-rails, coffee-rails, uglifier) |
| Testing | Rails built-in Test::Unit with fixtures |

---

## Directory Structure

```
treebook/
├── app/
│   ├── assets/
│   │   ├── images/
│   │   ├── javascripts/        # application.js, bootstrap.js, statuses.js.coffee
│   │   └── stylesheets/        # application.css, bootstrap.css, statuses.css.scss
│   ├── controllers/
│   │   ├── application_controller.rb   # Base: CSRF protection only
│   │   └── statuses_controller.rb      # Full RESTful CRUD for statuses
│   ├── helpers/
│   │   ├── application_helper.rb       # Empty
│   │   └── statuses_helper.rb          # Empty
│   ├── mailers/
│   ├── models/
│   │   ├── status.rb                   # Status model (attr_accessible :content, :name)
│   │   └── user.rb                     # User model (Devise + attr_accessible)
│   └── views/
│       ├── layouts/
│       │   └── application.html.erb    # Main layout with Bootstrap navbar
│       └── statuses/                   # index, show, new, edit, _form partials
├── config/
│   ├── environments/
│   │   ├── development.rb
│   │   ├── production.rb
│   │   └── test.rb
│   ├── initializers/
│   │   ├── devise.rb                   # Devise config (bcrypt stretches, mailer)
│   │   └── secret_token.rb             # Session secret (hardcoded — do not expose)
│   ├── application.rb                  # Main config; whitelist mass-assignment mode
│   ├── database.yml                    # SQLite paths per environment
│   └── routes.rb                       # devise_for :users + resources :statuses + root
├── db/
│   ├── migrate/                        # Three migrations (see below)
│   ├── schema.rb                       # Authoritative schema definition
│   └── seeds.rb                        # Empty seed file
├── test/
│   ├── fixtures/
│   │   ├── statuses.yml                # Two fixtures: :one, :two
│   │   └── users.yml                   # Empty placeholders
│   ├── functional/
│   │   └── statuses_controller_test.rb # 7 CRUD action tests
│   ├── unit/
│   │   ├── status_test.rb              # Empty stub
│   │   └── user_test.rb                # Empty stub
│   └── test_helper.rb
├── Gemfile
├── Gemfile.lock
├── Rakefile
└── config.ru
```

---

## Database Schema

### `users` table
Managed entirely by Devise. Key columns:

| Column | Type | Notes |
|---|---|---|
| `first_name` | string | |
| `last_name` | string | |
| `profile_name` | string | Unique display name |
| `email` | string | Unique, indexed; used for login |
| `encrypted_password` | string | bcrypt-hashed |
| `reset_password_token` | string | Indexed, unique |
| `sign_in_count` | integer | Tracked by Devise |
| `current_sign_in_ip` / `last_sign_in_ip` | string | IP tracking |

### `statuses` table

| Column | Type | Notes |
|---|---|---|
| `content` | text | The status message body |
| `user_id` | integer | Indexed FK to users — **not enforced by model yet** |
| `created_at` / `updated_at` | datetime | |

> **Note:** The `name` column was removed in migration `20150312113222`. The `Status` model still lists `:name` in `attr_accessible` and some views reference `status.name` — this is a known inconsistency that should be cleaned up.

---

## Models

### `User` (`app/models/user.rb`)
- Devise modules: `database_authenticatable`, `registerable`, `recoverable`, `rememberable`, `trackable`, `validatable`
- `attr_accessible`: `:email`, `:password`, `:password_confirmation`, `:remember_me`, `:first_name`, `:last_name`, `:profile_name`
- **Missing:** `has_many :statuses` association is not yet declared.

### `Status` (`app/models/status.rb`)
- `attr_accessible`: `:content`, `:name` (`:name` is stale — the column no longer exists)
- **Missing:** `belongs_to :user` association is not yet declared.

---

## Routes

```
devise_for :users      # full Devise auth routes under /users/...
resources :statuses    # GET/POST /statuses, GET/PUT/DELETE /statuses/:id
root to: 'statuses#index'
```

Run `rake routes` to see the full generated route table.

---

## Controllers

### `ApplicationController`
- `protect_from_forgery` enabled (CSRF protection)
- No `before_filter :authenticate_user!` — pages are publicly accessible by default

### `StatusesController`
- Standard scaffold-generated RESTful controller
- Responds to both HTML and JSON formats on all actions
- **No authentication required** — any visitor can create, edit, or delete statuses
- **No authorization** — users can edit/delete statuses they don't own
- Uses `Status.new(params[:status])` (Rails 3 style strong params via `attr_accessible`)

---

## Views & Frontend

- Layout: `app/views/layouts/application.html.erb` — Bootstrap fixed-top navbar, flash messages (notice/alert), `yield`
- Bootstrap CSS and JS are vendored in `app/assets/` (not loaded from a CDN)
- CoffeeScript files are per-resource stubs (currently empty logic)
- `statuses/index.html.erb` renders `status.name` which will be `nil` — this is a known bug

---

## Authentication (Devise)

Devise is configured in `config/initializers/devise.rb`:
- Strategy: `database_authenticatable`
- bcrypt stretches: **1 in test**, 10 in development/production
- No email confirmation required (`:confirmable` not enabled)
- Mailer sender: `please-change-me-at-config-initializers-devise@example.com` (placeholder — must be updated for production)
- Devise views are **not** checked in; defaults are used. Run `rails generate devise:views` to customize them.

---

## Development Workflow

### Setup
```bash
bundle install
rake db:create db:migrate
rails server
```

### Common Commands
```bash
rails server              # Start dev server on localhost:3000
rails console             # Interactive REPL with full app context
rake routes               # Print all routes
rake db:migrate           # Run pending migrations
rake db:rollback          # Roll back the last migration
rake db:schema:load       # Load schema from schema.rb (faster than re-running all migrations)
rake db:seed              # Run db/seeds.rb
rake test                 # Run the full test suite
rake test TEST=test/functional/statuses_controller_test.rb  # Run a single test file
```

### Generating Code
```bash
rails generate model ModelName field:type ...
rails generate controller ControllerName action1 action2
rails generate migration AddColumnToTable column:type
```

Always run `rake db:migrate` after generating a migration, then verify `db/schema.rb` reflects the change.

---

## Testing

- Framework: Rails Test::Unit (no RSpec)
- Fixtures in `test/fixtures/` — loaded automatically in every test
- Controller tests live in `test/functional/`
- Model tests live in `test/unit/` (currently empty stubs)

Run all tests:
```bash
rake test
```

The fixture `:one` in `test/fixtures/statuses.yml` is used as `@status` in the controller tests.

---

## Known Issues & Technical Debt

1. **`status.name` is nil everywhere** — The `name` column was dropped in migration `20150312113222`, but `attr_accessible :name`, the controller tests, and `views/statuses/index.html.erb` still reference it.

2. **No model associations declared** — `User` is missing `has_many :statuses` and `Status` is missing `belongs_to :user` even though the `user_id` FK column exists on the `statuses` table.

3. **No authentication enforcement** — `ApplicationController` does not call `before_filter :authenticate_user!`. All status CRUD actions are publicly accessible.

4. **No authorization** — Any visitor can edit or delete any status. There is no ownership check.

5. **Hardcoded secrets** — `config/initializers/secret_token.rb` and `config/initializers/devise.rb` contain plaintext secrets. These must be replaced with environment variables before production deployment.

6. **`user_id` not assigned on create** — `StatusesController#create` does not associate the new status with `current_user`.

---

## Conventions to Follow

- Use **Rails 3 mass-assignment style**: add permitted attributes to `attr_accessible` on the model (not strong params — that is Rails 4+).
- Keep controllers thin; put business logic in models.
- Add a migration for every schema change; never edit `schema.rb` directly.
- Use Devise helpers (`current_user`, `user_signed_in?`, `authenticate_user!`) for auth logic.
- Flash messages use the `:notice` (success) and `:alert` (error) keys.
- Respond to both `format.html` and `format.json` in controller actions to maintain API compatibility.
- Test files mirror `app/` structure: `test/unit/` for models, `test/functional/` for controllers.

---

## Environment Notes

- No `.env` file or environment variable loading is configured. Secrets are currently hardcoded.
- No CI/CD pipeline is configured.
- SQLite is used in all three environments (development, test, production). For a real production deployment, switch to PostgreSQL or MySQL and update `database.yml` and `Gemfile`.
