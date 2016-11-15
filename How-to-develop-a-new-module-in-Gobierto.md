Gobierto modules implement well defined and isolated features of the application. Examples of modules are:

- Gobierto Budgets: municipalities budgets visualization
- Gobierto Officials: senior officials official information and agenda publication

Modules can be activated or disabled by the **metadministrator**, but their code will be included in all the installations of Gobierto.

This page describes the steps needed to create a new module and integrate it in the application.

## Module basic attributes

Every module has a name and defines a namespace. These attributes are defined in `config/application.yml`:

```yml
default: &default
  site_modules:
    -
      name: Gobierto Development
      namespace: GobiertoDevelopment
    -
      name: Gobierto Budgets
      namespace: GobiertoBudgets
```

This namespace is applied to helpers, controllers, views, I18n keys, tests, and maybe other components such as the routes.

It's also used in `app/` folder to encapsulate models, controllers and views files.

```
app/
├── assets
│   ├── ...
├── controllers
│   ├── concerns
│   └── gobierto_budgets
├── helpers
│   └── gobierto_budgets
├── jobs
├── mailers
├── models
│   ├── concerns
│   └── gobierto_budgets
├── presenters
└── views
    ├── gobierto_budgets
    │   ├── budget_line_descendants
    │   ├── ...
    │   └── sites
    ├── layouts
    ├── sandbox
    │   └── 1605
    └── shared
```

## Models

If your module implements models, create a folder to store them with the module name, and remember to declare the class under the Ruby module name.

In case your model implements a relationship with other model outside the module, you shouldn't include the module name in the name of the relationship for readibility reasons, unless there is a name conflict.

Example:

```ruby
# preferred way
class User < AppplicationRecord
   has_many :posts, class_name: 'GobiertoPublications::Post'
end
```

vs.

```ruby
# we don't like this
class User < AppplicationRecord
   has_many :gobierto_publications_posts
end
```

If you create unit tests, define them in a folder with the module name.

## Controllers

Declare your controllers in a specific folder for the module, and declare your classes under the Ruby module namespace.

**TODO**:
- define how to check if the module is enabled in the site to prevent access to the controller

## Views

Declare your views in a specific folder for the module.

**TODO**:
- define what to do with a specific layout

## Routes

Module routes must be declared under a namespace specific for the module. Example:

```ruby
namespace :gobierto_budgets, path: '', module: 'gobierto_budgets' do
  constraints GobiertoSiteConstraint.new do
    get 'site' => 'sites#show'
    ...
  end
end
```
    
## Assets

### Stylesheets

__TBD__

### Javascripts

__TBD__

## I18n keys

Declare a folder for the module in `config/locales/`, but only **controllers** and **views** can be defined on it. **Models** and **routes** must be defined outside the module (this is because how Rails uses the namespace of I18n).

## Migrations

In case your module needs migrations, every migration you define needs to be preffixed with the namespace. Example:

```
rails g migration gobierto_budgets_add_budget_line_description
```

## Tests

__TBD__

## Admin permissions

In `app/models/admin/permission/` a subclass of `Admin::Permission` will be implemented, defining a scope, which will limit the access.

Example:

```ruby
class Admin::Permission::GobiertoBudgets < Admin::Permission
  default_scope -> do
    where(namespace: "site_module", resource_name: "gobierto_budgets")
  end
end
```
