Now that we have seen how to Model, Manager and Field interact, it's time to build our first queries. If you are familiar with other ORMs like Django's, then nothing on this page will seem out of the ordinary, as the method used is pretty much the same.

To make it easier to understand, let's assume we have created the following models:

    from rogue.models import Field, Model

    class Customer(Model):
        name: Field[str](max_char=50)
    
    class Pizza(Model):
        customer: Field[Customer]

# Passing Parameters to Fetching Methods

## Simple Lookups
Attribute lookup in RogueORM works by simply passing that parameter as a keyword argument, with it's value being the value to use for comparison. For example, if we want to get the customer with the name Patrick, we would do it like so: `Customer.get(name='patrick')`. This would return a Customer instance for Patrick.

## Relation Lookups
It is possible to traverse relations in the lookups. For example, if we wanted to know all the pizzas that Patrick ordered, then we could get them like this: `Pizza.where(customer__name='Patrick').` This would return a Manager with all the Pizzas that Patrick ordered.

## Different Lookups
The default lookup method is `equal`. However, other lookups exist or will be added in the future. Those lookups can be used like so: `name__equal`. The previous example would be identical with this lookup, as that is the default behaviour. See [Lookups](__Link to be added__) for more information.