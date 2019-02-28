**Search**
***

**US 01: Search**

US 01.01: Basic Cree Search
* US 01.01.01: As a Cree language learner, I want to search for a Cree word in any inflected word form.
* US 01.01.02: As a Cree language learner, I want to search for Cree words in Standard Roman Orthography (SRO).
* US 01.01.03: As a Cree language learner, I want to search for Cree words in Western Cree syllabics.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor is able to enter a search for a Cree word in SRO or syllabic form |
| **Trigger** |  An actor types a word and clicks search |
| **PreCondition** | The actor knows the word they want to search. |
| **PostCondition**| A request is compiled by the system to request a search result retrieval |
| **Flow** | 1. The actor types in the word they would like to search in either SRO or syllabic form <br> 2. The actor presses search <br> 3. The front-end sends a search request to the back end | 
| **Exceptions** | The actor enters in invalid characters, to which the system will generate an error message | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 01.02: Basic English Search
* US 01.02.01: As a Cree language learner, I want to search for an English word and find Cree translations (i.e. Cree words which are meaning-wise close to the English word).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor is able to enter a search for an English word |
| **Trigger** |  An actor types a word and clicks search |
| **PreCondition** | The actor has an English word to search for the Cree translation|
| **PostCondition**| A request is compiled by the system to request a search result retrieval |
| **Flow** | 1. The actor types in the word they would like to search in English <br> 2. The actor presses search <br> 3. The front-end sends a search request to the back end | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 01.03: Special Character Search
* US 01.03.01: As a Cree language learner, I want to specify long vowels with macrons (āēīō).
* US 01.03.02: As a Cree language learner, I want to specify long vowels with circumflexes (âêîô).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor would like to search for a Cree word that contains circumflexes (âêîô) and/or macrons (āēīō). |
| **Trigger** |  An actor types a word and clicks search |
| **PreCondition** | The word to be searched contains circumflexes (âêîô) and/or macrons (āēīō) |
| **PostCondition**| The text box contains a word with circumflexes (âêîô) and/or macrons (āēīō) |
| **Flow** | 1. The actor types a word to with circumflexes (âêîô) and/or macrons (āēīō) <br> 2. The circumflexes (âêîô) and/or macrons (āēīō) show in the text box | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | US 01.01 |
| **Related Artifacts** |  |

US 01.04: Informed Search
* US 01.04.01: As a Cree language learner, I want the search to auto-detect whether I’m searching in English or in Cree.
* US 01.04.02: As a Cree language learner, I want the search for a Cree word to tolerate a query which may be spelled in a non-standard or slightly incorrect way.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** |  |
| **Trigger** |  An actor types a word and clicks search |
| **PreCondition** | The actor has entered a word into the search box in either Cree SRO, Cree Syllabic, or English |
| **PostCondition**| The system can recognize if the word is Cree or English |
| **Flow** | 1. A search request is sent to the system after US 01.01 or US 02.01 <br> 2. The system determines whether the word is Cree or English | 
| **Exceptions** | The word is neither cree nor english, which will return an error that no search results were found| 
| **Includes**| US 01.01<br>US 02.01 |
| **Extends** | |
| **Related Artifacts** |  |


US 01.05: Dictionary Search
* US 01.05.01: As a Cree language educator, I want to see search results ONLY from certain dictionary sources.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Instructor |
| **Goal** | The actor searches for a word that only exists inside a specified dictionary |
| **Trigger** | An actor selects a specific dictionary in addition to their regular search |
| **PreCondition** | A word has been entered into the seach box |
| **PostCondition**| A request is sent to only find that word in a specific dictionary source |
| **Flow** | 1. A word is entered <br> 2. The actor selects a dictionary source <br> 3. A request is sent to the server | 
| **Exceptions** | The searched word does not exist inside that dictionary source, which will return an error that no search results were found | 
| **Includes**| |
| **Extends** | US 01.01<br>US 02.01 |
| **Related Artifacts** |  |

US 01.06: Autocomplete Search
* US 01.06.01: As a Cree language learner, I want to have autocomplete as I type my search term.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor is able to view possible completions for the word they are searching |
| **Trigger** | An actor begins typing a word |
| **PreCondition** | The text box is empty |
| **PostCondition**| Autocomplete options are presented to the actor underneath the textbox |
| **Flow** | 1. The actor begins typing a word <br> 2. The system shows possible words given the already entered text below the text box <br> 3. The actor can click an autocomplete word to their search | 
| **Exceptions** | | 
| **Includes**| US 01.01<br>US 02.01 |
| **Extends** | |
| **Related Artifacts** |  |

***
**Results**
***

**US 02: Display Search Results**

US 02.01: Display Search Results
* US 02.01.01 As a Cree language learner, I want to see a list of all words returned by the search result, and their definition and dictionary source

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | A clickable list of all words is returned with their definition and dictionary source |
| **Trigger** | The response is received from the backend query after a search request is sent |
| **PreCondition** | A search request was sent by the actor |
| **PostCondition**| All words matching the seach are displayed with their definition and dictionary source |
| **Flow** | 1. The backend sends the search results to the frontend <br> 2. The front end displays the search results for the actor | 
| **Exceptions** | No search results were found, which will show an error that their search returned no results | 
| **Includes**| US 01 |
| **Extends** | |
| **Related Artifacts** |  |

US 02.02: Search Result Ordering
* US 02.02.01: As a Cree language learner, I would like search results to appear in order of usage frequency (corpus-based frequency of base form, or probability of inflected word form based on a weighted computational model).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The displayed word results are in order of their weighted computational model |
| **Trigger** | The response is received from the backend query after a search request is sent |
| **PreCondition** | A search request was sent by the actor |
| **PostCondition**| All words matching the seach are displayed with their definition and dictionary source in order of their weighted computational model|
| **Flow** | 1.The search results are sorted<br> 2.The backend sends the search results to the frontend <br>3. The front end displays the search results for the actor  | 
| **Exceptions** | | 
| **Includes**| US 02.02 |
| **Extends** | |
| **Related Artifacts** |  |

**US 03: Display Word Information**

US 03.01: Basic Word Information
* US 03.01.01: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the linguistic breakdown
* US 03.01.02: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the definition
* US 03.01.03: As a Cree language learner, I want the ability to click on a word in the search results, and have it display the paradigms.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The linguistic breakdown, definition and paradigms of the word are displayed |
| **Trigger** | The actor clicks on a word from their search results |
| **PreCondition** | There are 1 or more search results returned |
| **PostCondition**| The specified information on that word is displayed |
| **Flow** | 1. The actor clicks on a word in their search results<br>2. The system displays the word's information | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | US 02.02 |
| **Related Artifacts** | US 02.01 |

US 03.02: Audio Recordings
* US 03.02.01: As a Cree language learner, I want to hear recordings of words, by multiple speakers (women and men).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner  |
| **Goal** | An actor can hear recordings of Cree words spoken by multiple speakers (both men and women) |
| **Trigger** | The actor clicks on a word from their search results |
| **PreCondition** | There are 1 or more search results returned |
| **PostCondition**| The recordings for that word are displayed |
| **Flow** | 1. The actor clicks on a word in their search results<br>2. The system displays the word's recordings in addition to basic word information | 
| **Exceptions** | There is no audio recordings available for this word, which will cause the button to become unclickable | 
| **Includes**| US 03.01 |
| **Extends** | |
| **Related Artifacts** |  |

US 03.03: Linguistic Features
* US 03.02.02: As a Cree language learner, I want to see expanded additional information about the various linguistic features in the linguistic analysis (e.g. hovering over ‘Preverb: nitâwi’ gives the approximate English translation ‘go and, go to; engaged in’)

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner  |
| **Goal** | An actor can expand the information of the various linguistic features in the linguistic analysis |
| **Trigger** | The actor hovers over portions of the linguistic analysis |
| **PreCondition** | There are 1 or more search results returned |
| **PostCondition**| A hover over window shows giving more information about the portion that the actor is hovering over |
| **Flow** | 1. The actor hovers over a portion of the linguistic analysis<br>2. The system displays the further information in a hover-over window| 
| **Exceptions** | There is no additional information for a portion, so it will not show any extra information | 
| **Includes**| US 03.01 |
| **Extends** | |
| **Related Artifacts** |  |

US 03.04: Derivational Related Verb Forms
* US 03.02.03: As a Cree language learner, I want to see the derivationally related forms of a verb.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner  |
| **Goal** | An actor can view the derivationally related forms of a verb |
| **Trigger** | The actor clicks on a word from their search results  |
| **PreCondition** | The word selected is a verb |
| **PostCondition**| The derivationally related forms are displayed |
| **Flow** | 1. The actor clicks on a word in their search results<br>2. The system displays the verbs derivationally related forms in addition to the basic information | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | US 03.01 |
| **Related Artifacts** |  |

**US 04: Display Paradigms**

US 04.01: Simple Paradigm Display
* US 04.01.01: As a Cree language learner, I want to see simplified inflectional paradigms.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner  |
| **Goal** | The simple inflectional paradigms for the word are shown  |
| **Trigger** | The actor clicks on a word from their search results |
| **PreCondition** | There are 1 or more search results returned |
| **PostCondition**| The simple inflectional paradigms for that word are shown |
| **Flow** | 1. The actor clicks on a word in their search results<br>2. The system displays the simple inflectional paradigms in the table | 
| **Exceptions** | | 
| **Includes**| US 03.01 |
| **Extends** | |
| **Related Artifacts** |  |

US 04.02: Full Paradigm Display
* US 04.02.01: As a Cree language educator, I want to see full inflectional paradigms.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Educator  |
| **Goal** | The full inflectional paradigms for the word are shown  |
| **Trigger** | The actor clicks on a word from their search results |
| **PreCondition** | There are 1 or more search results returned |
| **PostCondition**| The full inflectional paradigms for that word are shown |
| **Flow** | 1. The clicks the 'Full Inflections' tab on the table<br>2. The system displays the full inflectional paradigms in the table | 
| **Exceptions** | | 
| **Includes**| US 04.01 |
| **Extends** | |
| **Related Artifacts** |  |

US 04.03: Paradigm Language Modification
* US 04.03.01: As a Cree language learner, I want to see the inflectional paradigms for words in Standard Roman Orthography.
* US 04.03.02: As a Cree language learner, I want to see the inflectional paradigms in Western Cree syllabics.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor can choose to view the inflectional paradigms in either SRO or syllabic format |
| **Trigger** | The actor toggles the button to show either SRO or syllabic format |
| **PreCondition** | Paradigms are shown in the default format (Standard Roman Orthography) |
| **PostCondition**| Paradigms can be viewed in either SRO or syllabic form |
| **Flow** | 1.The inflectional paradigms are displayed<br>2.The actor toggles the button to choose between formats<br>3.The actor views the inflectional paradigms in their chosen format | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | US 04.01<br>US 04.02|
| **Related Artifacts** |  |

US 04.04: Additional Paradigm Information through Hovering
* US 04.04.01: As a Cree language learner, I want to see additional information about the row/column labels in the paradigm tables (e.g. when hovering over a column/row label, getting e.g. a pop-up window with a more lay translation or explanation for a linguistic term, e.g. ‘Independent’ <-> ‘ni/ki form’, ‘Conjunct <-> ‘ê-form’, ‘Plural’ <-> ‘Many’, ‘Locative’ <-> ‘in/on/at’, or vice versa, i.e. a linguistic term popped up for a lay term).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | An actor can view additional information about the paradigm tables |
| **Trigger** | The actor hovers over portions of the paradigm tables |
| **PreCondition** | The paradigm table has been displayed |
| **PostCondition**| A hover over window shows giving more information about the portion that the actor is hovering over |
| **Flow** | 1. The actor hovers over a portion of the paradigm table<br>2. The system displays the further information in a hover-over window| 
| **Exceptions** | There is no additional information for a portion, so it will not show any extra information | 
| **Includes**| US 04.01<br>US 04.02 |
| **Extends** | |
| **Related Artifacts** |  |

***
**General**
***
**US 05: Change site Language**

US 05.01: Primary Language View
* US 05.01.01: As a Cree language learner, I want to see all written Cree in Western Cree syllabics.
* US 05.01.02: As a Cree language learner, I want to see all non-definition text written in English.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor is able to toggle the Cree language display to either SRO or syllabic form |
| **Trigger** | The actor clicks the toggle button to change the Cree language display format |
| **PreCondition** | Cree words are displayed on the screen |
| **PostCondition**| The Cree words are now shown in the actors specified format |
| **Flow** | 1. The actor toggles the button to the language they would like the Cree words to be displayed in<br>2. The system changes all Cree words to that formatting | 
| **Exceptions** | There is no valid translation from SRO sro to syllabic format, so the format will remain in SRO | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 05.02: Secondary Language View
* US 05.02.01: As a Cree language educator, I want to see all non-definition text written in Cree (SRO).
* US 05.02.02: As a Cree language educator, I want to see all non-definition text written in Cree (syllabics).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Educator |
| **Goal** | The actor is able to toggle the language display to either English, Cree SRO or Cree syllabic form |
| **Trigger** | The actor clicks the toggle button to change the language display format |
| **PreCondition** | Words are displayed on the screen |
| **PostCondition**| The words are now shown in the actors specified format |
| **Flow** | 1. The actor toggles the button to the language they would like the words to be displayed in<br>2. The system changes all words to that formatting | 
| **Exceptions** | There is no valid translation from one format to another, so the format will remain in its original form| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

**US 06: Browser Extension**

US 06.01: Browser Extension Functionality
* US 06.01.01: As a Cree language learner, I want to be able to invoke the dictionary by clicking a Cree word on a webpage, and get a pop-up window with the lemma/base form of the word and the English translation of the lemma (i.e., like a browser extension).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor can select cree words on external webpages and have the english translation and definition shown |
| **Trigger| An actor clicks on a cree word in an external webpage |
| **PreCondition** | A cree word exists in an external web page |
| **PostCondition**| The english translation and definition is shown in an over-window display |
| **Flow** | 1.A cree word is highlighted<br>2.The actor clicks on the highlighted cree word<br>3. An over-window display is shown with the english translation and definition | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

**US 07: Browser Support**

US 07.01: Offered Browser Support
* US 07.01.01: As a Cree language learner, I want to search for words on my smartphone.
* US 07.01.02: As a Cree language educator, I want to access all online features in Internet Explorer 11.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner, Cree Language Educator |
| **Goal** | An actor can view the webpages and all its functionality either on a smartphone or in Internet Explorer 11 |
| **Trigger** | An actor opens the webpage on either a smartphone or Internet Explorer 11 |
| **PreCondition** | The actor has a smartphone or Internet Explorer 11 and is connected to the internet|
| **PostCondition**| The webpage is shown with full functionality |
| **Flow** | 1.The actor navigates to our webpage on either a smartphone or Internet Explorer 11<br>2. The webpage is displayed to the actor in fully functional form | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

***
**Offline Functionality**
***

**US 08: Offline Functionality**

US 08.01: Basic Offline Functionality
* US 08.01.01: As a Cree language learner, I want to access definitions and paradigms offline.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | The actor is able to access definitions and paradigms offline  |
| **Trigger** | The actor attempts to access definitions and paradigms |
| **PreCondition** | The actor is not connected to the internet  |
| **PostCondition**| The definitions and paradigms are displayed to the user, despite their lack of connectivity |
| **Flow** | 1.The actor attempts to access the definitions and paradigms<br>2. The system recognizes the actor is offline<br>3. The system displays the definitions and paradigms | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 08.02: Render Time
* US 08.02.01: As a Cree language learner, I want to see pages render in under 1 second in offline-mode. 

|  Category | Description |   
|---|---|  
| **Participating Actors** | Cree Language Learner |
| **Goal** | A page is rendered in under 1 second in offline-mode |
| **Trigger** | A request for definitions and paradigms is sent |
| **PreCondition** | The actor is offline |
| **PostCondition**| The page is rendered in under 1 second |
| **Flow** | 1. An offline request is sent<br>2. The page is rendered in under 1 second | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

***
**Administrator & Maitenance Functionality**
***

**US 09: Administrator Functions**

US 09.01: Data Updating
* US 09.01.01: As an Administrator, I want to integrate words from multiple dictionary sources.
* US 09.01.02: As an Administrator, I want to make updates to paradigm layouts.
* US 09.01.03: As an Administrator, I want an easy way (such as a spreadsheet) to add new words to the dictionary AND the computational model.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Website Administrator |
| **Goal** | The website administrator can updated data sources (dictionary/paradigm layouts) to the application |
| **Trigger** | A data source requires change |
| **PreCondition** | The website administrator has the updated data source |
| **PostCondition**| The updated data source is reflected in the application |
| **Flow** | 1. The administrator uploads a new file to the server<br> 2. The server processes that file into the database<br> 3. The server reboots to reflect the new information in future searches | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.02: Further Language Integration
* US 09.02.01: As a software maintainer, I would like to adapt the codebase for use with other, richly inflectional languages, unrelated to Cree (e.g. Tsuut’ina [Dene], Haida [isolate], or Nakoda [Siouan]).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer |
| **Goal** | The website can be expanded to include different inflectional languages that are not related to cree |
| **Trigger** | The software maintainer has the structure for a new inflectional language |
| **PreCondition** | The language does not yet exist inside the cree dictionary |
| **PostCondition**| The language's information now exists inside the application's databases |
| **Flow** | 1.The software maintainer uploads relevant files to the applications sources<br>2.The software maintainer executes the script to have information uploaded to the system | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.03: Web-Crawler Optimization
* US 09.03.01: As a software maintainer, I want each word and word form to be indexable by web crawlers (e.g., by specifying a sitemap.xml), so that inflected forms of words appear in web search results (e.g., Google, Bing, DuckDuckGo).

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** | The words and word forms can be found in popular search engines |
| **Trigger** | A user of the system searches a popular search engine for a word, and cree dictionary has results available there |
| **PreCondition** | The word exists inside cree dictionary |
| **PostCondition**| The word appears in the search engine's search results |
| **Flow** | 1.A user of the system searches the search engine for a cree word<br>2.Some of the search engine's results returned are from the cree dictionary domain<br>3.The user can select the search result and be brought to the relevant page in cree dictionary | 
| **Exceptions** | The word does not exist inside cree dictionary, and therefore will not appear in the search engine's results| 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.04: Refactoring
* US 09.04.01: As a software maintainer, I want a clear refactor plan that describes how the codebase can be accommodated to add features in the future. Refactoring implies the presence of automated testing.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.05: Continuous Integration
* US 09.05.01: As a software maintainer, I want tests to automatically run in continuous integration on push.
* US 09.05.02: As a software maintainer, I want changes deployed to production automatically when the build passes continuous integration.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.06: Code Style
* US 09.06.01: As a software maintainer, I want a code style guide to automatically be enforced.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.07: Documentation
* US 09.07.01: As a software maintainer, I want documentation for all subsystems.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.08: Development Environment
* US 09.08.01: As a software maintainer, I want to set up a new development environment with a single, easy-to-type command.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.09: Testing
* US 09.09.01: As a software maintainer, I want to know the test coverage of the primary branch.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.10: Hosting
* US 09.10.01: As a software maintainer, I want the site to be hosted exclusively over HTTPS.
* US 09.10.02: As a software maintainer, I want the server to do the minimum amount of work per each request—especially when rendering a page containing a paradigm.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

US 09.11: String Formatting
* US 09.11.01: As a software maintainer, I want strings to be stored and compared using the NFC Unicode normalization form.

|  Category | Description |   
|---|---|  
| **Participating Actors** | Software Maintainer  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |