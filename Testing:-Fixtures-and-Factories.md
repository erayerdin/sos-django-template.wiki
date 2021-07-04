# Fixtures

 > Recommended Reading: [Pytest Fixtures](https://docs.pytest.org/en/stable/fixture.html)

In SOS Django Template, fixtures reside in `projects.fixtures` package. You can directly add your fixture in `__init__.py` file.

```python
# file: project/fixtures/__init__.py

def token():
    # whatever you do to get a token

# file: later in a test file

def test_foo(token):
    # do something with token and do some assertions
```

Or you can, as well, separate your fixtures in separate modules in `project.fixtures`. In that case, however, you should:

i. either add that module in `conftest.py` at the root in your project<br>
ii. or write `from .module import fixture` to `project/fixtures/__init__.py`

# Factories

 > Recommended Reading: [Factoryboy](https://factoryboy.readthedocs.io/en/stable/) and [Pytest Factoryboy](https://pytest-factoryboy.readthedocs.io/en/stable/)

In Laravel, you can create [model factories](https://laravel.com/docs/master/database-testing#defining-model-factories), which you can use while testing or simply populating your database.

Django does not have this solution as built-in. However, we've got some quality packages to have the same thing. [factoryboy](https://factoryboy.readthedocs.io/en/stable/) makes it easier to generate model instances while [pytest-factoryboy](https://pytest-factoryboy.readthedocs.io/en/stable/) integrates it with pytest.

We recommend residing your factories in `your_app_name/factories.py` file for each app in your project. One example is `core/factories.py` file.

```python
import factory
from django.contrib.auth.hashers import make_password
from pytest_factoryboy import register

from core import models


@register
class UserFactory(factory.django.DjangoModelFactory):
    password = factory.LazyFunction(lambda: make_password("111111"))
    is_superuser = False
    is_staff = False
    is_active = True

    class Meta:
        model = models.CoreUser

    @factory.lazy_attribute
    def username(self):
        count = models.CoreUser.objects.count() + 1
        return f"user{count}"

    @factory.lazy_attribute
    def email(self):
        count = models.CoreUser.objects.count() + 1
        return f"user{count}@example.com"
```

This file is a great example to show you:

1. how you can create a model factory: extending `factory.django.DjangoModelFactory` and defining `Metal` class with `model` field
2. how you can register it to pytest: the `@register` decorator
3. how you can use a method to define a field: `LazyFunction` used in `password` field
4. how to avoid clashing unique fields: `@factory.lazy_attribute` used in `username` and `email` methods

Also, each time you create a `factories.py`, you must remember to add it to `conftest.py`. When you register a factory, it will be able to be used in tests as fixtures, resulting in snake_cased name. So `CoreUserFactory` above will result in two different fixtures that can be used in tests: `core_user` and `core_user_factory`.

## Built-in Factory Fixtures

### From SOS Django Template

As told in the section beforehand, `core_user` and `core_user_factory` can be used in tests. `core_user` can be used to quickly get an instance while `core_user_factory` can be used to dynamically create an instance or more than one instance.

```python
def test_foo(core_user):
    core_user.username
    # do some assertions

def test_bar(core_user_factory):
    # a single instance with different parameter
    core_user_factory(is_staff=True)

    # multiple instances
    for _ in range(5):
        core_user_factory()

    # do some assertions
```

### From 3rd-Party Packages

Installed 3rd-party packages might have their own fixtures that can be used in test. One of them is [pytest-django](https://pytest-django.readthedocs.io/en/stable/index.html). It has many useful [helpers](https://pytest-django.readthedocs.io/en/stable/helpers.html), which means [markers](https://pytest-django.readthedocs.io/en/stable/helpers.html#markers), [fixtures](https://pytest-django.readthedocs.io/en/stable/helpers.html#fixtures). You can inject a HTTPClient instance without importing it, start live server and kill it on exit, access/mutate settings etc.