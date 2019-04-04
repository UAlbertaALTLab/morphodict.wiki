# Prerequisites:
- [Special Dependencies](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Install-Special-Dependencies)

# Linux
- Clone Repo
- Follow https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-16-04

> sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3 npm\
> sudo pip3 install virtualenv\
> cd /opt\
> sudo git clone https://github.com/cmput401-winter2019/cree-intelligent-dictionary.git \
> sudo chmod 777 -R cree-intelligent-dictionary\
> cd cree-intelligent-dictionary\
> npm install\
> npm run build\
> virtualenv env\
> source env/bin/activate\
> pip install -r requirements.txt\
> cd CreeDictionary\
> ./manage.py migrate


