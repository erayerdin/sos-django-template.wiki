# Requirements

In order to use SOS Django Template, you must have the dependencies below satisfied:

 - Python 3.7+
 - Django 2.2+ (`pip install "django<3"` and `$HOME/.local/bin` in your `PATH` variable)
 - [Poetry](https://python-poetry.org/)

 > **Why not Django 3?**
 >
 > Django 3.2 and 2.2 is LTS at the moment of writing this documentation. Major version changes in Django means 3rd party package developers to migrate to that as well. We believe 2.2 is supported very well in terms of 3rd party packages at this point. So, Django 3 is not an aim for this template for now.

This template is built under the environment below, so you better have same or similar environment in order to not fail on installing or development phase:

 - **Ubuntu 20.04**: I personally use Ubuntu server to deploy my applications so Ubuntu is my choice.

# Installation

## System Dependencies

`ubuntu20.requirements.bash` script contains all the dependencies for system and installs it for you. If you have another system on your hand, you can check it out and install those manually and provide a pull request to this project if you'd like to. For more information, see our Contribution Guide (TODO).

To install system dependencies, run:

```bash
bash ubuntu20.requirements.txt
```

## Setting Up Project

This is usually how you create a Django project:

```bash
django-admin startproject PROJECT_NAME
```

This command also has a `--template` flag that can be used to get a template online, which is a ZIP file.

You can create a SOS Django Template project by doing:

```bash
django-admin startproject PROJECT_NAME --template https://github.com/erayerdin/sos-django-template/archive/master.zip
```

`master.zip` is the `master` branch of this repository, which contains the latest released version of SOS Django Template. If you'd like to get a specific version, you can also do:

```bash
django-admin startproject yourProjectName --template https://github.com/erayerdin/sos-django-template/archive/refs/tags/<VERSION_HERE>.zip
```

Change `<VERSION_NAME>` with the version you'd like to have. You can check out [Releases](https://github.com/erayerdin/sos-django-template/releases) page to see the versions you can install.

## Installing Project Dependencies

`cd` into the project's directory and do:

```bash
poetry shell  # creates a new poetry environment
poetry install  # install prod and dev dependencies
```

If you are in the production environment, you can easily opt out of development dependencies by doing this:

```bash
poetry install --no-dev  # install only prod dependencies
```

## Configuration

### Pre-Commit

[pre-commit](https://pre-commit.com/) checks for a couple of things before you commit to your repository, such as if the code you commit is properly formatted or if the imports are properly sorted etc.

It is optional but a good practice to use pre-commit. To install it, do:

```
pre-commit install
```

Sometimes, you might get errors while committing your code in your development phase. The case is usually your imports are not sorted and your code is not formatted. The thing is, `black` and `isort` automatically does it for you. So if you have error on pre-commit, do `git add WHATEVER` and `git commit` again to stage and commit formatted files again.

### `.env` file

In the project root, you will find `.env.example` file. Rename this file to `.env`. You have to *uncomment and change* the `DJANGO_SECRET_KEY` line in order to run Django. Also, check database and internalization settings and change them to your needs as well.

### Minor Stuff

 - You might want to change some parts of `pyproject.toml` file such as project name, version and license.
 - You might want to change or remove `LICENSE.txt`.

***

At this point, you are ready to start development. Well done!