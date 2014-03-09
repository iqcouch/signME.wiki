> Phase-Design

Descrierea entitatilor primare folosite in aplicatie.

# Introduction

Se definesc urmatoarele clase de obiecte:

* Document
* DocumentTemplate
* WorkFlow
* Task
* PlaceholderDetail
* Message

----

# Details

Detalierea fiecarei clase in parte:

  - _Document_
 * DocumenteTemplate template;
 * String userId; // creatorul documentului - request creator
 * String name;
 * String status; // IN_PROGRESS || COMPLETED
 * String [ ] reviewers; // lista cu user ids sau usernames celor care au semnat sau modificat documentul
 * String pdfLink; // calea absoluta catre pdf-ul stocat pe server; apare la finalizarea fluxului
 * String htmlBody; // corpul documentului
 * String currentTask; // id-ul Task-ului din WorkFlow care trebuie completat

  - _DocumentTemplate_
 * String name;
 * int version;
 * String description; // scurta descriere daca numele nu este concludent
 * String department; // numele departamentului daca este un template specific, altfel ia valoarea: GENERAL
 * String htmlBody; // corpul template-ului de documente
 * WorkFlow flow; // definitia de flux asociata

  - _WorkFlow_
 * String name;
 * int version;
 * String description; // scurta descriere daca numele nu este concludent
 * Task [ ]  taskList; // succesiunea de pasi ce trebuie indepliniti, pentru a completa un document pe acest flux

  - _Task_
 * String id; // START, TASK1, TASK2, ..., END
 * String list; // defineste view-ul in care e vizibil un document care se afla la un anume task: current, request_status, history
 * String transition; // id-ul unui task din acelasi flux care trebuie completat urmatorul
 * String assignedUser; // poate fi un user (sau SEF_DEPARTAMENT_FINANCIAR)
 * PlaceholderDetail [ ]  todos; // modificari ce trebuie facute asupra documentului, la un pas, care afecteaza un set de placeholder-e
 * bool requestMessage; // defineste daca pe tranzitia din acest task se cere si un text lamuritor utilizatorului.

  - _PlaceholderDetail_
 * String placeholderId; // id-ul care se regaseste in template
 * String type; // autocomplete, text, date, textArea, checkbox
 * String label; // daca type != autocomplete 

  - _Message_
 * String sender; // id user
 * String receiver; // id user
 * String body; // textul mesajului
 