New:

    Entity.new → EntityForm.new → ERB

Edit:

    Entity.find(id) → EntityForm.new → ERB

Create:

    params → EntityForm.new → EntityBuilder.build! → Entity.create!

Update:

    params → EntityForm.new → EntityBuilder.update! → Entity.update!


EntityController:

``` ruby
before_action :set_form, only: [:create, :update]

def new
  @form = EntityForm.new(Entity.new)
end

def edit
  @form = EntityForm.new(Entity.find(id))
end

def set_form
  @form = EntityForm.new(params)
end

def create
  EntityBuilder.build!(@form)
rescue ValidationError
  flash
  render :new
end

def update
  EntityBuilder.update!(EntityForm.new(params))
rescue ValidationError
  flash
  render :edit
end
```

--

FormObject:

- Normalize ActionController::Params data for model create/update.
- Group form parameters by model.
