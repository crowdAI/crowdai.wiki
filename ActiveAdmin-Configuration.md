### Bootstrap

- Bootstrap is added with the ActiveBootstrapSkin gem

```ruby
gem 'active_bootstrap_skin'
```

### Index Page

#### Selectable Column

Add the ```selectable_column``` field to the index


```
  index do
    selectable_column
    column :challenge
    column :status
    column :page_views
    column :participant_count
    column :submission_count
    actions
  end
```

#### Friendly ID   

crowdAI uses the ```friendly_id``` gem extensively, and if this is set up with finders in the model, ActiveAdmin will find it.

```ruby
  friendly_id :challenge, use: [:slugged, :finders]
```

#### Reskinning

- https://gist.github.com/bigfive/6017435
- https://github.com/rstgroup/active_skin
- https://github.com/cle61/arctic_admin
- https://github.com/paladini/activeadmin-themes