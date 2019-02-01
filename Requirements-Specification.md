[User Story](https://github.com/cmput401-winter2019/cree-intelligent-dictionary/wiki/User-Story)

# Use Cases

## Search

### UC01.01 List Search result

US 01.01.01 
As a Cree language learner, I want to search for a word with Cree word in any inflected word form

US 01.01.02 
As a Cree language learner, I want to search for a word with English 

US 01.01.03 
As a Cree language learner, I want to search for word with Western Cree syllabics.

US 01.01.04 
As a Cree language learner, I want the search to auto-detect whether I’m searching in English or in Cree or in Western Cree syllabic

US 01.01.05 
As a Cree language learner, I want the search for a Cree word to tolerate a query which may be spelled in a non-standard or slightly incorrect way.

US 01.01.06 
As a Cree language learner, I want to have autocomplete as I type my search term.

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Gain list of word match the Searched Keyword |
| **Trigger** | User input keywords to search for word definition |
| **PreCondition** | User knows word or keywords that they are searching for |
| **PostCondition**| Word match with entered keywords will be listed |
| **Flow** | 1. User input keywords that they are searching for<br>1.1 As user input keyword, system show autocomplete of the word in search field<br>1.2 As user input keyword, system auto-detect input language (English, Cree, Syllabic)<br>2.System search for matching word from data and returns list of matching words <br> 3. Screen move to ‘Search Result’| 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

### UC01.02 Search with Special Character

US 01.02.01 
As a Cree language learner, I want to specify long vowels with macrons (āēīō).

US 01.02.02 
As a Cree language learner, I want to specify long vowels with circumflexes (âêîô).

|  Category | Description |   
|---|---|  
| **Participating Actors** | User (Cree language learner, Cree language instructor, …) |
| **Goal** | Input Special character in search field |
| **Trigger** | 1. User wants to include special character in word searching<br>2. Word user searching for contain special character |
| **PreCondition** | User knows word or keywords that they are searching for |
| **PostCondition**| Special character is in search field  |
| **Flow** | 1. User clicks on special character button<br> 2.System inputs special character in search field | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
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
| **Flow** | 1. User clicks on word from list shown in ‘Search Result’<br> 2.System gains word information <br> 3. screen move to ‘Display words’, and display information<br> 3.1 result display selected word in form of Cree, English, Syllabic <br> 3.2 Result display shows with special character if contain in word <br> 3.3 Result display shows paradigm| 
| **Exceptions** | | 
| **Includes**| |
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
| **Trigger** | 1. User wants see different format of paradigm |
| **PreCondition** | User wants to see more or less inflectional paradigm |
| **PostCondition**| Shows list of paradigm in format user chosen  |
| **Flow** | 1. User clicks on tab of choices for paradigm format in ‘Display words’<br> 2.System gains word for format chosen <br> 3. paradigm area in  ‘Display words’ display in chosen format | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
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
| **PreCondition** | User chose to change the web page language from choice of english, cree, syllabic  |
| **PostCondition**| Web page shown using language chosen  |
| **Flow** | 1. User clicks on language at top right of any interface<br> 2. System reloads the same page <br> 3. Web page displays in language chosen | 
| **Exceptions** | | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** |  |

