# Prerequisites:
- [Special Dependencies](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Install-Special-Dependencies)

# Install
> git clone https://github.com/cmput401-winter2019/cree-intelligent-dictionary.git \
> cd cree-intelligent-dictionary\
> pip3 install -r requirements.txt\
> npm install\
> npm run dev

# [Build Database](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Maintenance#build-database)

# Run Development Server
> cd CreeDictionary\
> python3 manage.py runserver

# Run Tests
#### Django
> python CreeDictionary/manage.py test API --keepdb

#### Front-end
> npm run e2e

#### Importer
> cd DictionaryImporter
> ./RunTest.sh