Now that we have seen how to Model, Manager and Field interact, it's time to build our first queries. If you are familiar with other ORMs like Django's, then nothing on this page will seem out of the ordinary, as the method used is pretty much the same.

To make it easier to understand, let's assume we have created the following models:

    from rogue.models import Field, Model

    class Customer(Model):
        name: Field[str](max_char=50)
    
    class Toping(Model):
        ingredient: Field[str](max_char=30)
    
    class Pizza(Model):
        customer: Field[Customer]
        topings: Field[Toping](many_to_many=True)

# Passing Parameters to Fetching Methods

## Simple Lookups
Attribute lookup in RogueORM works by simply passing that parameter as a keyword argument, with it's value being the value to use for comparison. For example, if we want to get the customer with the name Patrick, we would do it like so: `Customer.get(name='patrick')`. This would return a Customer instance for Patrick.