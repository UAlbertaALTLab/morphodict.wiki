[User Story](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/User-Story)
# Use Cases
## Search
### UC01.01 Search Word

US 01.01.01 
As a Cree language learner, I want to search for a word with Cree word in any inflected word form

US 01.01.02 
As a Cree language learner, I want to search for a word with English 

US 01.01.03 
As a Cree language learner, I want to search for word with Western Cree syllabics.

US 01.01.04
As a Cree language learner, I want to have autocomplete as I type my search term.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Submit word request |
| **Trigger** | User wants to search for word in English for its Cree/Syllabic translation or in Cree/Syllabic for its English translation |
| **PreCondition** | User knows complete or incomplete spelling of word or keywords that they want to search |
| **PostCondition**| Sends request to system to search for word/keyword that user input |
| **Flow** | 1. User input word/keywords that they are searching for<br>1.1 As user input keyword, system show autocomplete of the word in search field<br>2. As the user clicks on ‘submit’ button it send out search request of user input to system | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### UC01.02 List Search result

US 01.02.01
As a Cree language learner, I want the search to auto-detect whether I’m searching in English or in Cree or in Western Cree syllabic

US 01.02.02 
As a Cree language learner, I want the search for a Cree word to tolerate a query which may be spelled in a non-standard or slightly incorrect way.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Gain list of words that matches the user input |
| **Trigger** | System gains request to search for user input |
| **PreCondition** | User sends request to search the word |
| **PostCondition**| Word matches with user input will be listed |
| **Flow** | 1. System gains request and user input<br>1.1 The system auto-detects the language(English, Cree, Syllabics) of user input<br>2. System converts user input using FST, search word from dictionary source, and gains informations of matching words. <br>3. Screen move to ‘Search Result’<br>4. Lists the word matched the user input | 
| **Exceptions** | 1. System could not find any matching words<br>1.1 Screen move to ‘Search Result’, shows message that there was no result where we lists the word matched the user input | 
| **Includes**| Search Word |
| **Extends** | |
| **Related Artifacts** |  |

### UC01.03 Search with Special Character

US 01.03.01 
As a Cree language learner, I want to specify long vowels with macrons (āēīō).

US 01.03.02 
As a Cree language learner, I want to specify long vowels with circumflexes (âêîô).

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Input (a) Special character(s) in search field |
| **Trigger** | User wants to include special character in word they are searching for |
| **PreCondition** | User knows complete or incomplete spelling of word or keywords that they want to search |
| **PostCondition**| Special character is in search field  |
| **Flow** | 1. User clicks on special character button<br> 2. System inputs special character in search field | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | Search Word |
| **Related Artifacts** |  |

## Result

### UC02.01 Show Definition

US 02.01.01 As a Cree language learner, I want to see its definition in English

US 02.01.02 
As a Cree language learner, I want to see its definition in Cree translations
* If searching for english to cree (i.e. Cree words which are meaning-wise close to the English word).

US 02.01.03 
As a Cree language learner, I want to see its definition in Western Cree syllabics.

US 02.01.04 
As a Cree language learner, I want to see the linguistic breakdown of my Cree search query.

US 02.01.05 
As a Cree language learner, I want to see all written Cree in Standard Roman Orthography with circumflexes (âêîô).

US 02.01.06 
As a Cree language learner, I want to see all written Cree in Standard Roman Orthography with macrons (āēīō).

US 02.01.07 
As a Cree language learner, I want to see an inflectional paradigm.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Show definition of selected word |
| **Trigger** | 1. User wants see word definition |
| **PreCondition** | User wants to know the definition of the word listed from search result |
| **PostCondition**| Shows definition of the word and paradigm  |
| **Flow** | 1. User clicks on word from list shown in ‘Search Result’<br> 2. Screen move to ‘Display words’, and display information<br> 2.1 Result display selected word in form of Cree, English, Syllabic <br> 2.2 Result display shows with special character if contain in word <br> 2.3 Result display shows paradigm| 
| **Exceptions** | | 
| **Includes**| List Search Result |
| **Extends** | |
| **Related Artifacts** |  |

### UC02.02 Change Paradigm Format

US 02.02.01 
As a Cree language learner, I want to see simplified inflectional paradigms.

US 02.02.02 
As a Cree language educator, I want to see full inflectional paradigms.

US 02.02.03 
As a Cree language learner, I want to see the derivationally related forms of a verb.


|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | See different format paradigm |
| **Trigger** | User wants see different format of paradigm |
| **PreCondition** | User wants to see more or less inflectional paradigm |
| **PostCondition**| Shows list of paradigm in format user chosen  |
| **Flow** | 1. User clicks on tab of choices for paradigm format in ‘Display words’<br> 2. System gains word for format chosen <br> 3. Paradigm area in  ‘Display words’ display in chosen format | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | Show Definition |
| **Related Artifacts** |  |

## General

### UC03.01 Change Site Language 

US 03.01.01
As a Cree language learner, I want to see all non-definition text written in English.

US 03.01.02
As a Cree language educator, I want to see all non-definition text written in Cree (SRO).

US 03.01.03
As a Cree language educator, I want to see all non-definition text written in Cree (syllabics).

US 03.01.04
As a Cree language learner, I want to see the inflectional paradigms in Standard Roman Orthography.

US 03.01.05
As a Cree language learner, I want to see the inflectional paradigms in Western Cree syllabics.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Change the web page language |
| **Trigger** | User wants to change the web page language |
| **PreCondition** | User chose to change the web page language from choice of English, Cree, Syllabic  |
| **PostCondition**| Web page shown using language chosen  |
| **Flow** | 1. User clicks on language at top right of any interface<br> 2. System reloads the same page <br> 3. Web page displays in language chosen | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |