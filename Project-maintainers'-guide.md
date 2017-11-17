# A guide for maintainers

As several people now have commit privileges - here's some notes on how 'to do' various tasks

## Translations

Translation strings are managed through Transifex - [here's the project page](https://www.transifex.com/django-fiber/django-fiber/dashboard/).

The intention is to always have several maintainers (at present there are 2).

If you are listed as maintainer on Transifex, here's a checklist of common actions that you can perform:

Get translated strings from Transifex and add them to your local copy of the project - the following assumes that you have already set up your connection to Transifex on your local computer:

    cd <fiber folder of project>
    tx pull -a --force 
    django-admin.py compilemessages

If any strings in the project have been modified, they need to be sent up to Transifex for translation:

    cd <fiber folder of project>
    django-admin.py makemessages --all
    tx push --source --translations
