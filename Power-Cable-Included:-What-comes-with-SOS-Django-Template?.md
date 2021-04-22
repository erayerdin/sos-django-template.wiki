SOS Django Template comes with widely used and useful 3rd-party dependencies and preconfigured them to be instantly used by you. You can check out the list [here](https://github.com/erayerdin/sos-django-template/blob/master/pyproject.toml).

# Development Dependencies

SOS Django Template comes with development dependencies shown below:

 - [Pytest Django](https://pytest-django.readthedocs.io/en/stable/): This project integrates Pytest with Django. Pytest is a widely used testing solution in Python community and comes with more useful features than standard and built-in solutions such as fixture, sessioning, parametrizing, raw assertion, human-readable output and stuff like these. 
 - [Pytest PUDB](https://github.com/wronglink/pytest-pudb): This is an integration of Pytest with PUDB. PUDB is a debugger to further investigate the memory.
 - [Black](https://black.readthedocs.io/en/stable/): Black is a great code formatter. It keeps your code in a readable format.
 - [isort](https://pycqa.github.io/isort/): isort is an import sorting solution to keep your imports in a clean order.
 - [pre-commit](https://pre-commit.com/): pre-commit makes it easier to add hooks that you run before you commit. SOS Django Template already configured it for you, so whenever you commit, pre-commit runs black and isort on staged files and formats them for you.
 - [Flake8 Django](https://github.com/rocioar/flake8-django): Flake8 linter integrated into Django, warning you about some situations.
 - [ipython](https://ipython.org/): iPython is a very advanced Python shell on terminal with colors and autocomplete on tab.
 - [Django Debug Toolbar](https://django-debug-toolbar.readthedocs.io/en/latest/): DDT is a debug toolbar residing at the right side of your web pages (only in development phase) to see various information about the request such as how much time it took to render, how many SQL queries were made, request information etc.

# Production Dependencies

SOS Django Template comes with production dependencies shown below:

 - [Django Rest Framework](https://www.django-rest-framework.org/): Django Rest Framework is a fully-featured REST framework solution, not only providing the serialization of data to many types (JSON or XML), but also providing a solid foundation on authorization, authentication, caching, throttling, routing, pagination, filtering etc.
 - [Celery](https://docs.celeryproject.org/en/stable/): Celery is a asynchronous task queue tool with task scheduling support.
 - [Environs](https://github.com/sloria/environs): Environs is a `.env` utility to define and use environment variables to run the application.
 - [Django Extensions](https://django-extensions.readthedocs.io/en/stable/): Django Extensions is a mix of utilities including custom commands, fields, admin extensions etc.