## Database migration

Run migration commands:

    $ python manage.py syncdb
    $ python manage.py migrate

Check configuration and data:

    $ python manage.py cms check
    $ python manage.py cms delete_orphaned_plugins
    $ python manage.py cms moderator on
