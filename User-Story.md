***
[Project Description](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/Project-Description)
***
**Search**

***
**US 01: Search**

US 01.01: Basic Search
* US 01.01.01: As a Cree language learner, I want to search for a Cree word in any inflected word form and see its definition in English, alongside an inflectional paradigm.
* US 01.01.02: As a Cree language learner, I want to search for an English word and find Cree translations (i.e. Cree words which are meaning-wise close to the English word).
* US 01.01.03: As a Cree language learner, I want to search for Cree words in Standard Roman Orthography (SRO).
* US 01.01.04: As a Cree language learner, I want to search for Cree words in Western Cree syllabics.
* US 01.01.05: As a Cree language learner, I want to specify long vowels with macrons (āēīō).
* US 01.01.06: As a Cree language learner, I want to specify long vowels with circumflexes (âêîô).

US 01.02: Informed Search
* US 01.02.01: As a Cree language learner, I want the search to auto-detect whether I’m searching in English or in Cree.
* US 01.02.02: As a Cree language learner, I want the search for a Cree word to tolerate a query which may be spelled in a non-standard or slightly incorrect way.

US 01.03: Dictionary Search
* US 01.03.01: As a Cree language educator, I want to see search results ONLY from certain dictionary sources.

US 01.04: Autocomplete Search
* As a Cree language learner, I want to have autocomplete as I type my search term.

***
**Results**
***

**US 02: Display Search Results**

US 02.01: Display Search Results
* US 02.01.01 As a Cree language learner, I want to see a list of all words returned by the search result, and their definition and dictionary source

US 02.02: Search Result Ordering
* US 02.02.01: As a Cree language learner, I would like search results to appear in order of usage frequency (corpus-based frequency of base form, or probability of inflected word form based on a weighted computational model).

**US 03: Display Word Information**

US 03.01: Basic Word Information
* US 03.01.01: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the linguistic breakdown
* US 03.01.02: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the definition
* US 03.01.03: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the paradigms.

US 03.02: Additional Word Information
* US 03.02.01: As a Cree language learner, I want to hear recordings of words, by multiple speakers (women and men).
* US 03.02.02: As a Cree language learner, I want to see expanded additional information about the various linguistic features in the linguistic analysis (e.g. hovering over ‘Preverb: nitâwi’ gives the approximate English translation ‘go and, go to; engaged in’)
* US 03.02.03: As a Cree language learner, I want to see the derivationally related forms of a verb.
* US 03.02.04: As a Cree language learner, I want to see expanded additional information about the various linguistic features in the linguistic analysis (e.g. hovering over ‘Preverb: nitâwi’ gives the approximate English translation ‘go and, go to; engaged in’)

**US 04: Display Paradigms**

US 04.01: Simple Paradigm Display
* US 04.01.01: As a Cree language learner, I want to see simplified inflectional paradigms.

US 04.02: Simple Paradigm Display
* US 04.02.01: As a Cree language educator, I want to see full inflectional paradigms.

US 04.03: Paradigm Language Modification
* US 04.03.01: As a Cree language learner, I want to see the inflectional paradigms for words in Standard Roman Orthography.
* US 04.03.02: As a Cree language learner, I want to see the inflectional paradigms in Western Cree syllabics.

US 04.04: Additional Paradigm Information through Hovering
* US 04.04.01: As a Cree language learner, I want to see additional information about the row/column labels in the paradigm tables (e.g. when hovering over a column/row label, getting e.g. a pop-up window with a more lay translation or explanation for a linguistic term, e.g. ‘Independent’ <-> ‘ni/ki form’, ‘Conjunct <-> ‘ê-form’, ‘Plural’ <-> ‘Many’, ‘Locative’ <-> ‘in/on/at’, or vice versa, i.e. a linguistic term popped up for a lay term).
***
**General**
***
**US 05: Change site Language**

US 05.01: Primary Language View
* US 05.01.01: As a Cree language learner, I want to see all written Cree in Western Cree syllabics.
* US 05.01.02: As a Cree language learner, I want to see all non-definition text written in English.

US 05.02: Secondary Language View
* US 05.02.01: As a Cree language educator, I want to see all non-definition text written in Cree (SRO).
* US 05.02.02: As a Cree language educator, I want to see all non-definition text written in Cree (syllabics).

**US 06: Browser Extension**

US 06.01: Browser Extension Functionality
* US 06.01.01: As a Cree language learner, I want to be able to invoke the dictionary by clicking a Cree word on a webpage, and get a pop-up window with the lemma/base form of the word and the English translation of the lemma (i.e., like a browser extension).

**US 07: Browser Support**

US 07.01: Offered Browser Support
* US 07.01.01: As a Cree language learner, I want to search for words on my smartphone.
* US 07.01.02: As a Cree language educator, I want to access all online features in Internet Explorer 11.

**US 08: Offline Functionality**

US 08.01: Basic Offline Functionality
* US 08.01.01: As a Cree language learner, I want to access definitions and paradigms offline.

US 08.02: Render Time
* US 08.02.01: As a Cree language learner, I want to see pages render in under 1 second in offline-mode. 

**US 09: Administrator Functions**

US 09.01: Data Updating
* US 09.01.01: As an Administrator, I want to integrate words from multiple dictionary sources.
* US 09.01.02: As an Administrator, I want to make updates to paradigm layouts.
* US 09.01.03: As an Administrator, I want an easy way (such as a spreadsheet) to add new words to the dictionary AND the computational model.

US 09.02: Further Language Integration
* US 09.02.01: As a software maintainer, I would like to adapt the codebase for use with other, richly inflectional languages, unrelated to Cree (e.g. Tsuut’ina [Dene], Haida [isolate], or Nakoda [Siouan]).

US 09.03: Web-Crawler Optimization
* US 09.03.01: As a software maintainer, I want each word and word form to be indexable by web crawlers (e.g., by specifying a sitemap.xml), so that inflected forms of words appear in web search results (e.g., Google, Bing, DuckDuckGo).

US 09.04: Refactoring
* US 09.04.01: As a software maintainer, I want a clear refactor plan that describes how the codebase can be accommodated to add features in the future. Refactoring implies the presence of automated testing.

US 09.05: Continuous Integration
* US 09.05.01: As a software maintainer, I want tests to automatically run in continuous integration on push.
* US 09.05.02: As a software maintainer, I want changes deployed to production automatically when the build passes continuous integration.

US 09.06: Code Style
* US 09.06.01: As a software maintainer, I want a code style guide to automatically be enforced.

US 09.07: Documentation
* US 09.07.01: As a software maintainer, I want documentation for all subsystems.

US 09.08: Development Environment
* US 09.08.01: As a software maintainer, I want to set up a new development environment with a single, easy-to-type command.

US 09.09: Testing
* US 09.09.01: As a software maintainer, I want to know the test coverage of the primary branch.

US 09.10: Hosting
* US 09.10.01: As a software maintainer, I want the site to be hosted exclusively over HTTPS.
* US 09.10.02: As a software maintainer, I want the server to do the minimum amount of work per each request—especially when rendering a page containing a paradigm.

US 09.11: String Formatting
* US 09.11.01: As a software maintainer, I want strings to be stored and compared using the NFC Unicode normalization form.
