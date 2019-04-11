# Sprint 1 Marks

##Breakdown

| Component                  | Mark   |
|----------------------------|--------|
| Requirements Specification | 10/20  |
| UI Navigation Diagram      | 10/15  |
| High Level Design          | 1/15  |
| Release Planning           | 1/20  |
| Project Overview           | 5/15  |
| Meetings                   | 8/10  |
| Wildcard                   | 5/5    |
| Total                      | 40/100 |


## Comments

1. Missing a Gantt chart/storymap
2. No issues in Github issues
3. General Task Breakdown is not detailed enough; Sprints should be broken down by week, and down to more granular tasks.
4. Glossary should also include terms that are used but may have a distinctive meaning in your project (eg. )
5. Meeting minutes don't list attendance
6. Meeting minutes lack context (it is hard to understand the objective or outcome of the meeting)
7. Meeting minutes seem to be linked at the bottom of every page. Is this intentional?
8. High level design does not contain architecture diagram (ie. how will the frontend and backend interact?) and technologies to be used are not listed anywhere (beyond the UML diagram saying "Django models")
9. Code architecture is not clear from UML diagram. It looks like the only entities contained are some database models.
10. UI Navigation diagram does not have links to user stories, or descriptions of the screens.
11. Use cases have some grammatical inconsistencies that make them hard to follow
12. Use cases do not cover the architectural requirements. (eg. As an administrator, I want the ability to import new words)
13. Use cases could be broken down. It's hard to tell if they're incomplete as they are not specific enough.
14. No numbering/indication of which ones belong to MVP

# Sprint 2 Marks

##Breakdown

| Component                  | Mark   |
|----------------------------|--------|
| Requirements Revised		 | 5/5  |
| UI Navigation Diagram      | 20/20  |
| Detailed Design          	| 10/20  |
| Codebase           		| 20/30  |
| Tests           			| 2/10  |
| Meetings                   | 5/10  |
| Wildcard                   | 3/5    |
| Total                      | 65/100 |

1. Missing tests
2. App was not mobile friendly
3. No deployment to review
4. Missing class diagram
5. "Not a sequence diagram due to the Importer multiprocessor nature". Am I not supposed to interpret this as a sequence diagram? 
6. Your sequence diagram does not reflect the workflow of the application when it is running for users..
7. Recommend following git flow.
8. React components should live in their own folders


* Note: Mark has been adjusted from 65 to 75

# Sprint 3 Marks


| Component                  | Mark   |
|----------------------------|--------|
| Requirements Revised		 | 5/5  |
| Detailed Design          	| 8/10  |
| Codebase           		| 32/35  |
| Tests           			| 15/20  |
| Meetings                   | 10/10  |
| Wildcard                   | 15/15  |
| Total                      | 90/100 |

## Comments

1. Issues in github could be clearer; either refer to a story or else have a more descriptive title/description
2. Why does "back to the top" have a bullet on it?
3. Bug with loading. If a word doesn't exist loading stays there
4. your high level design diagrams are still a bit hard to understand. Also some of them are labelled "Sprint 3" and some of them aren't, should I interpret that as only the ones labelled "sprint 3" are relevant?
5. "Magic" strings in codebase
6. Clean up the UML. Don't need multiple versions of the diagram from different sprints
7. Good job setting up CI for your project
8. Folder structure is a little bit confusing/messy. For example, under the React folder, there's a cypress folder but the cypress.json file is not under the Cypress folder.  Additionally, why are there django files within the React folder? And what is the difference between CreeDictionary and API folder? Are they for the same web server?
9. Missing some e2e/integration tests. Backend tests seem a bit "happy path" as they assume that the whole system runs end to end (no mocking)
10. Styling on the mobile app looks like it could use some refinement; pleas ensure you check this before the final sprint.


# Sprint 4 Marks

| Component                  | Mark   |
|----------------------------|--------|
| Code and Documents Sync		 | 5/10  |
| Deployment/Env Documentation     | 10/10  |
| Codebase           		| 30/35  |
| Tests           			| 20/20  |
| Meetings                   | 10/10  |
| Wildcard                   | 10/15    |
| Total                      | 85/100 |

## Comments

1. Inconsistent naming/misnaming of files/variables. (eg. locales, not locals). 
2. General lack of polish in portions of the app (eg. No Result instead of No results, lack of mobile friendly gestures, search bar slightly off kilter)
3. Missing a user manual? 
4. Missing high level architecture diagram/deployment diagram