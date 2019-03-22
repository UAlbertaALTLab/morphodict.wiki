## React Sequence Diagram
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/React_Sequence_Diagram.png)
## React Class Diagram
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/React_Class_Diagram.png)
## Search Flow Chart
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/Search_Flow_Chart.png)
## DisplayWord Chart
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/DisplayWord_Flow_Chart.png)
## Import Sprint 1
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/Import.png)
## Import Sprint 3
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/Import_Sprint2_Revised.png)
## Class Models
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/UML.png)
## Request-Respond
![UML](http://cosh.em.slouple.com/CMPUT401/High-level%20Design/Request-Respond.png)
---

Front-end sends a request to back-end after a search.

Back-end responds with json that contains a list of Word objects (if the object is Lemma, inflections is empty).

---

Front-end sends a request to back-end for a word details.

Back-end responds with json that contains a Lemma object with inflections filled.

---

Front-end loads language file from server depending on the language code stored in cookies.

Front-end parses the file so that UI elements can load translations if needed.