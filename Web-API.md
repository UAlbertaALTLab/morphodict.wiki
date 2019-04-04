## Web API
### Search
**/Search/\{QueryString\}**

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
**/DisplayWord/\{Lemma\}**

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
