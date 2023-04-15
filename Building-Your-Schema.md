# Overview
Much like Django and most ORMs, RogueORM makes use of Models to define database tables and fields. These Models are defined by inheriting from `rogue.models.model`. Fields are defined by using `rogue.models.Field` as the type, with the python type that will be used in square brackets.

Here is a simple example of a basic model definition:

    from rogue.models import Field, Model 
    
    class User(Model):
        username: Field[str](max_char=50)
        description: Field[str | None]
        age: Field[int]
        group_name: Field[str](max_char=20) = 'Whales'

In this example, the User model defines 4 fields: 
- username, which will be a CharField and will correlate to a `VARCHAR(50) NOT NULL` in the database;
- description, which will be a TextField and will correlate to a `TEXT` in the database. Note the piping of `str` and `None` in the brackets. This is the way to tell RogueORM that this field is nullable.
- age, which will be an IntegerField and will correlate to a `INTEGER NOT NULL` in the database.
- group_name, which will be a CharField and will correlate to a `VARCHAR(20) NOT NULL DEFAULT 'Whales'` in the database. Assigning a value to the field will set it as the default for that field.

To get a better idea of all the fields currently defined and the ones coming in future versions of RogueORM, see [Defining Fields] (__link to be added__).

# Working with relations
A relational database is not complete without relations. RogueORM allow 3 types of relations: Foreign Keys, One to One and Many to Many.

## Available Relations
### ForeignKey
To define a foreign key, simply pass the Model of the relation instead of a python type in the brackets of the field typing like so: `other_model: Field[OtherModel]`. Under the hood, this will create an `other_model_id` in the database, which will be used to link to the other model. The `other_model_id` can be used directly on the model instance if needed to avoid extra queries. 

### OneToOne
Very similar to the ForeignKey, the many to many is defined by passing the other model in the typing. The only difference is that the Field typing must be called with `one_to_one=True`. Example: `other_model = Field[OtherModel](one_to_one=True)` The only difference is that the reverse relation will return a Model instead of a Manager, meaning that there can only ever be one item in either direction.

### ManyToMany
As for the ForeignKey and OneToOne relations, simple pass the other model to the typing. Instead of writing `one_to_one`, write many_to_many so: `other_models = Field[OtherModel](many_to_many=True)`. The value returned when calling `model.other_models` will be a Manager.