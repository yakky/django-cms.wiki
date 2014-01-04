## Settings migration

## Database migration

Run migration commands:

    $ python manage.py syncdb
    $ python manage.py migrate djangocms_text_ckeditor 0001 --fake
    $ python manage.py migrate djangocms_twitter 0001 --fake
    $ python manage.py migrate

Check configuration and data:

    $ python manage.py cms check
    $ python manage.py cms fix-mptt
    $ python manage.py cms delete_orphaned_plugins
    $ python manage.py cms moderator on

## Template migration

1. Migrate header / footer and other common placeholders to static_placeholder (http://django-cms.readthedocs.org/en/develop/advanced/templatetags.html#static-placeholder)