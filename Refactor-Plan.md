# Support Other Languages
### - Change Database Scheme / Django Model
- Create new relation table for lemma and word so that a word can contain multiple lemmas
- Combine Attribute and InflectionForm together into a single table Property where it links a word (instead of just Lemma or Inflection) to a property(+N, +A, +V, 1s, etc)
- A word does not have to be a lemma or an inflection
- For example: ni-nehiyawi-kiskiwahamakosin
- word.context = ni-nehiyawi-kiskiwahamakosin
- lemmaA.context = nehiyawi
- lemmaB.context = kiskiwahamako
- word.lemmas = {lemmaA, lemmaB}
- word.properties = {"1s", "complex"}

This should give enough flexibility for support different languages.

### - Change and Create New DictionaryParser.py to Support Other Dictionary Formats

### - Change DictionaryImporter.py to Support the New Models
- Changes are based on how FST results are returned with different language.

# Switch DB Server
- Add db connection in Django settings
- Update sqlSPs.py in DictionaryImporter project to support new DB connection
- Update DictionaryImporter.py to take in a DB connection instead of just sqlite3 db filename.

# CSS Template
* The CSS Template we currently using, uses BootStrap v4 
### - Change Template that use Bootstrap
* Put downloaded new template file to ../CreeDictionary/React/static/cssTemplate folder
* Replace the link path for stylesheet in index.html
### - Change Template that does not use BootStrap
* Put downloaded new template file to ../CreeDictionary/React/static/cssTemplate folder
* Replace the link path for stylesheet in index.html
* Then the className will be needed to change according to the template using


# IE 11