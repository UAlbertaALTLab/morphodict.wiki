## Update Source Code
> git pull\
> npm install\
> npm run build\
> source env/bin/activate\
> pip install -r requirements.txt\
> cd CreeDictionary\
> python ./manage.py migrate\
> python ./manage.py collectstatic\
> deactivate\
> sudo systemctl restart apache2
### *CHANGE DEBUG TO False IN CreeDictionary/CreeDictionary/settings.py*

## Update XML Dictionary Source
- Replace files in CreeDictionary/API/dictionaries
- Build Database

## Update FST Lookup
- Bump fst_lookup version in requirements.txt
- pip3 install -r requirements.txt
- Build Database if needed

## Update FST Files
- Replace files in CreeDictionary/API/fst
- Build Database if needed


## Build Database
Change file names in DictionaryImporter.py if needed
> cd DictionaryImporter\
> python3 DictionaryImporter.py