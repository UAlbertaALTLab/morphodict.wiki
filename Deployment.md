# Relevant Page:
- [Special Dependencies](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Install-Special-Dependencies)

# Linux
> sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3 npm\
> sudo pip3 install virtualenv\
> cd /opt\
> sudo git clone https://github.com/cmput401-winter2019/cree-intelligent-dictionary.git \
> sudo chmod 777 -R cree-intelligent-dictionary\
> cd cree-intelligent-dictionary\
> npm install\
> npm run build\
> virtualenv env/\
> source env/bin/activate\
> pip install -r requirements.txt\
> cd CreeDictionary\
> python ./manage.py migrate\
> python ./manage.py collectstatic\
> deactivate\
> sudo ufw allow 'Apache Full'

- Upload dictionary XML as specified in Special Dependencies

> source env/bin/activate\
> cd DictionaryImporter\
> python ./DictionaryImporter.py\
> deactivate
- Then follow https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-16-04#configure-apache

Example added text to /etc/apache2/sites-available/000-default.conf:

        Alias /static /opt/cree-intelligent-dictionary/CreeDictionary/static

        <Directory /opt/cree-intelligent-dictionary/CreeDictionary/static>
                Require all granted
        </Directory>

        <Directory /opt/cree-intelligent-dictionary/CreeDictionary/CreeDictionary>
                <Files wsgi.py>
                        Require all granted
                </Files>
        </Directory>

        WSGIDaemonProcess CreeDictionary python-home=/opt/cree-intelligent-dictionary/env python-path=/opt/cree-intelligent-dictionary/CreeDictionary
        WSGIProcessGroup CreeDictionary
        WSGIScriptAlias / /opt/cree-intelligent-dictionary/CreeDictionary/CreeDictionary/wsgi.py

> cd ../\
> cd CreeDictionary\
> sudo chown :www-data db.sqlite3\
> sudo systemctl restart apache2

### *CHANGE DEBUG TO False IN CreeDictionary/CreeDictionary/settings.py*

## For updating the deployment, see [Maintenance](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Maintenance#update-source-code)
