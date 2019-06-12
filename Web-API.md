### Search
**/cree-dictionary/_search/\{QueryString\}**

The parameter query string can be anything such as:
- English word
- Cree word
- Cree Inflection
- Cree Incomplete Inflection
- Misspelled Cree Words

A JSON Object will be returned. The structure is:

- "analysis" is an optional property that has an array of strings describing the FST result

- "words" property has an array of lemma objects
  - "id" Lemma unique id
  - "context" The lemma itself
  - "type" Type of the lemma, can be N, V, IPV or Empty
  - "language" Language of the lemma (crk = Cree, eng = English)
  - "word_ptr" Word unique id
  - "attributes" An array of attibute objects
    - "id" Attribute ID
    - "name" Attribute Name (Ex: "N" or "A" or "D" for a NAD word)
    - "fk_lemma" Lemma Unique ID
  - "definitions" An array of definition objects
    - "id" Definition ID
    - "context" The definition itself
    - "source" Dictionary Source
    - "fk_word" Word Unique ID


### DisplayWord
**/cree-dictionary/_displayWord/\{Lemma\}**

The parameter Lemma must be in its exact SRO form.

A JSON Object will be returned. The structure is:

- "lemma" property is a lemma object (Same structure as above)
- "inflections" properties is an array of inflection objects
  - "id" Inflection unique id
  - "context" The inflection itself
  - "type" Type of the inflection, can be N, V, IPV or Empty
  - "language" Language of the inflection (crk = Cree, eng = English)
  - "word_ptr" Word unique id
  - "inflectionForms" An array of inflection form objects
    - "name" Inflection Form Name (Ex: "V" or "TA" or "Ind" for a {lemma}+V+TA+Ind inflection)
  - "definitions" An array of definition objects **(Optional)**
    - "id" Definition ID
    - "context" The definition itself
    - "source" Dictionary Source
    - "fk_word" Word Unique ID

### TranslateCree
**/cree-dictionary/_translate-cree/\{CreeWord\}**

The parameter CreeWord can be inflected or un-accented.

A JSON Dictionary will be returned. For word `niskak`, it looks like:
```json
{
    "translation": [
        {
            "lemma": "niska",
            "analysis": "+N+A+Sg",
            "definitions": [
                {"definition": "goose", "source": "MD"},
                {"definition": "goose", "source": "CW"},
            ],
        },
        {
            "lemma": "niska",
            "analysis": "+N+A+Obv",
            "definitions": [
                {"definition": "goose", "source": "MD"},
                {"definition": "goose", "source": "CW"},
            ],
        },
    ]
}
```
 The structure is:

- "translation" is an array of translations and analyses of \{CreeWord\}, recognized as differently inflected lemmas. 
  - "lemma" is a string of the analyzed lemma, which can be different from \{CreeWord\}.
  - "analysis" is the inflection tags of the lemma.
  - "definitions" is an array of dictionaries, which are definitions given by different souces.
    - "definition" is the English definition of the lemma given by a specific source
    - "source" is the source of the definition