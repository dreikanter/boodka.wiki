New:

    Entity.new → EntityForm.new → ERB

Edit:

    Entity.find(id) → EntityForm.new → ERB

Create:

    params → EntityForm.new → EntityBuilder.build! → Entity.create!

Update:

    params → EntityForm.new → EntityBuilder.update! → Entity.update!
