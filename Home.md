Welcome to the photomanager wiki!

This wiki is a work in progress (well, the entire project is). Definitely not ready for production usage.

## Development Environment Setup

* You want to have [Vagrant](https://www.vagrantup.com/) installed.
* You also need [Virtualbox](https://www.virtualbox.org/).
* You need a Nextcloud instance for authentication. You may be able to get away with adding the following to `secret.py` (see below):
  
  ```python
  AUTHENTICATION_BACKENDS += ['django.contrib.auth.backends.ModelBackend']
  ```

  and then using `pipenv run ./manage.py createsuperuser` to create a user.

Clone this repository.

You will then need to copy `photomanager/settings/secret.sample.py` to `photomanager/settings/secret.py`, and change the settings in there as follows:

* `SECRET_KEY`: the Django secret key, as described [here](https://docs.djangoproject.com/en/3.1/ref/settings/#secret-key). You could generate one using

   ```python
   from django.core.management.utils import get_random_secret_key
   print(get_random_secret_key())
   ```

* `DEBUG`: Set to `False` in production, `True` in development. See [this](https://docs.djangoproject.com/en/3.1/ref/settings/#debug).
* `ALLOWED_HOSTS`: If `DEBUG` is `False`, then you will need to add a list of hosts where this `photomanager` instance can be accessed here.
* `SOCIAL_AUTH_REDIRECT_IS_HTTPS`: If you are running this behind a reverse proxy and you are using HTTPS, set this to `True`.
* `SOCIAL_AUTH_NEXTCLOUD_KEY` and `SOCIAL_AUTH_NEXTCLOUD_SECRET`: Create an OAuth2 application in your Nextcloud instance, as described [here](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/oauth2.html), then place your client identifier and secret in these variables respectively. The redirect URL is `http[s]://[HOST]/complete/nextcloud`.
* `NEXTCLOUD_URI` is the hostname of your Nextcloud instance, and it is used when redirecting a user to Nextcloud for authentication.

Then run

```bash
vagrant up
```

in the root directory. Vagrant will take care of the rest of the provisioning.

Then, to get a shell inside your virtual machine that Vagrant just provisioned, run

```bash
vagrant ssh
```

Then, within this shell, to start the development servers, run

```bash
/home/vagrant/photomanager/scripts/start_servers.sh
```

This script installs dependencies twice: one time as the `vagrant` user, and a second time as the `root` user.

Then, it starts a `tmux` session with `celery -A photomanager worker -l INFO` and `./manage.py runserver 0.0.0.0:8000`.

Point your browser to `localhost:8000` to access `photomanager`.

You will need to do something like this (`pipenv run ./manage.py shell_plus` to get a Django shell) to make your user an admin:

```python
user = User.objects.get(username='[USERNAME - your Nextcloud username]')
user.is_superuser = True
user.is_staff = True
user.save()
```