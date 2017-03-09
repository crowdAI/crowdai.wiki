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

crowdAI uses the ```friendly_id``` gem extensively, and this must be defined to ActiveAdmin for those resources in a controller block.

```ruby
  controller do
    def find_resource
      scoped_collection.friendly.find(params[:id])
    end
  end
```