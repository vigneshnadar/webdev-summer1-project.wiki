THE TOPIC CHOSEN IS A BOOK DISCOVERY, SHARING AND RATING WEBSITE LIKE GOODREADS

[SEQUENCE DIAGRAM](https://www.lucidchart.com/invitations/accept/13a1aa1a-ea90-46f8-9f28-5da19ea9e0c2)

The sequence diagram has the following objects
1. 2 user objects (author and reader)
2. 2 domain objects content and contentstore
3. 1 API FROM GOODREADS

As per requirements the following interaction has been captured
Users to users : Users follow author, users follow other users
Users to domain objects: Author publishes content, Users bookmark and review content, users search content store
Domain objects to domain objects : ContentStore stores content, content notifies contentstore
System to an external REST API: search query from system to goodreads api



[CLASS DIAGRAM]
(https://www.lucidchart.com/invitations/accept/67a89495-4de4-4234-b391-1906a5e25fb5)

The class diagram has the following classes
1. User
2. Reader
3. AdminUser
4. Author
5. Content
6. ContentStore
7. Book
8. Blog

Explanation is provided below for the requirements
Cardinality
At least one class(es) modeling user(s) : Reader, Author, AdminUser
Class(es) modeling additional user roles, if applicable based on team size and graduate level

At least two class(es) modeling domain object(s). Actual number based on team size : Content, ContentStore

At least one one to many relation: one AdminUser manages many readers

At least one many to many relation: author can many books. books can have many authors
 
At least one aggregation : Content is an aggregation of reviews. If content is deleted then corresponding reviews are deleted

At least one composition : ContentStore is a composition of content. if content is deleted content is still alive

At least one generalization: Book and Blog are generalized as Content. Reader, Author and AdminUser are generalized as User

At least one relation between users: Readers follows other Readers. AdminUser manages readers and authors. Readers follow author

At least one relation between domain objects: ContentStore stores content

At least one relation between users and domain objects: Reader reviews content

At least one enumeration: contenttype: fiction, non fiction, autobiography



