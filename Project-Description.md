***
[Google Doc](https://docs.google.com/document/d/1vVa3NqsgduowwSek7o9QYqQvqtJghaDciD0HmtXaEwA/edit?usp=sharing)
<br>Create Cree/Syllabic to English and English to Cree/Syllabic dictionary, that can define and return the linguistic analysis of word.
***
# Search
## Primary
* As a Cree language learner, I want to search for a Cree word in any inflected word form
* As a Cree language learner, I want to search for an English word and find Cree translations
* As a Cree language learner, I want to search for words on my smartphone.
* As a Cree language learner, I want the search to auto-detect whether I'm searching in English or in Cree.
* As a Cree language learner, I want the search for a Cree word to tolerate a query which may be spelled in a non-standard or slightly incorrect way.
* As a Cree language learner, I want to search for Cree words in Standard Roman Orthography (SRO).
* As a Cree language learner, I want to search for Cree words in Western Cree syllabics.
* As a Cree language learner, I want to specify long vowels with macrons (āēīō).
* As a Cree language learner, I want to specify long vowels with circumflexes (âêîô).
## Secondary
* As a Cree language learner, I would like search results to appear in order of usage frequency (corpus-based frequency of base form, or probability of inflected word form based on a weighted computational model).
* As a Cree language learner, I want to have autocomplete as I type my search term.
# Result
## Primary
* As a Cree language learner, I want to search for a Cree word in any inflected word form and see its definition in English, alongside an inflectional paradigm.
* As a Cree language learner, I want to search for an English word and find Cree translations (i.e. Cree words which are meaning-wise close to the English word).
* As a Cree language learner, I want to see the linguistic breakdown of my Cree search query.
* As a Cree language learner, I want to see all written Cree in Standard Roman Orthography with circumflexes (âêîô).
* As a Cree language learner, I want to see all written Cree in Standard Roman Orthography with macrons (āēīō).
* As a Cree language learner, I want to see all written Cree in Western Cree syllabics.
* As a Cree language learner, I want to see all non-definition text written in English.
* As a Cree language educator, I want to see all non-definition text written in Cree (SRO).
* As a Cree language educator, I want to see all non-definition text written in Cree (syllabics).
* As a Cree language learner, I want to see the inflectional paradigms for words in Standard Roman Orthography.
* As a Cree language learner, I want to see the inflectional paradigms in Western Cree syllabics.
* As a Cree language learner, I want to see simplified inflectional paradigms.
* As a Cree language educator, I want to see full inflectional paradigms.
* As a Cree language educator, I want to see search results ONLY from certain dictionary sources.
## Secondary
* As a Cree language learner, I want to hear recordings of words, by multiple speakers (women and men).
* As a Cree language learner, I want to see the derivationally related forms of a verb.
* As a Cree language learner, I want to see expanded additional information about the various linguistic features in the linguistic analysis (e.g. hovering over ‘Preverb: nitâwi’ gives the approximate English translation ‘go and, go to; engaged in’)
* As a Cree language learner, I want to see additional information about the row/column labels in the paradigm tables (e.g. when hovering over a column/row label, getting e.g. a pop-up window with a more lay translation or explanation for a linguistic term, e.g. ‘Independent’ <-> ‘ni/ki form’, ‘Conjunct <-> ‘ê-form’, ‘Plural’ <-> ‘Many’, ‘Locative’ <-> ‘in/on/at’, or vice versa, i.e. a linguistic term popped up for a lay term).
# Offline
## Secondary
* As a Cree language learner, I want to access definitions and paradigms offline.
# Admin
## Primary
* As an Administrator, I want to integrate words from multiple dictionary sources.
* As an Administrator, I want to make updates to paradigm layouts.
## Secondary
* As an Administrator, I want an easy way (such as a spreadsheet) to add new words to the dictionary AND the computational model.
# Software maintainer
## Primary
* As a software maintainer, I want a clear refactor plan that describes how the codebase can be accomodated to add features in the future. Refactoring implies the presence of automated testing.
* As a software maintainer, I want tests to automatically run in continuous integration on push.
* As a software maintainer, I want changes deployed to production automatically when the build passes continuous integration.
* As a software maintainer, I want a code style guide to automatically be enforced.
* As a software maintainer, I want documentation for all subsystems.
* As a software maintainer, I want to set up a new development environment with a single, easy-to-type command.
* As a software maintainer, I want to know the test coverage of the primary branch.
* As a software maintainer, I want strings to be stored and compared using the NFC Unicode normalization form.
* As a Cree language learner, I want to see pages render in under 1 second in offline-mode.
* As a software maintainer, I want the site to be hosted exclusively over HTTPS
* As a software maintainer, I want the server to do the minimum amount of work per each requestâ€”especially when rendering a page containing a paradigm.
## Secondary
* As a software maintainer, I would like to adapt the codebase for use with other, richly inflectional languages, unrelated to Cree (e.g. Tsuutâ€™ina [Dene], Haida [isolate], or Nakoda [Siouan]).
* As a software maintainer, I want each word and word form to be indexable by web crawlers (e.g., by specifying a sitemap.xml), so that inflected forms of words appear in web search results (e.g., Google, Bing, DuckDuckGo).
# Other
## Primary
* As a Cree language educator, I want to access all online features in Internet Explorer 11.
## Secondary
* As a Cree language learner, I want my browser to add the app as a search engine.
* As a Cree language learner, I want to be able to invoke the dictionary by clicking a Cree word on a webpage, and get a pop-up window with the lemma/base form of the word and the English translation of the lemma (i.e., like a browser extension).