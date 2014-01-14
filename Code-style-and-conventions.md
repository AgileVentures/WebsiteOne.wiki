<font size="2" color="green"><ul>
<li>In order to keep the code style consistent across the project</li>
     <li> As a project maintainer</li>
     <li> I would like to have a document which describes accepted code style</li>
     <li> And I would like developers to follow it</li>
     <li> And I would like the document to be maintained by the code reviewer and updated with pull requests from project members</li>
</ul></font>

1.  Altering someone's code - be polite:
    * Discuss the issue with the author on skype (or by other means)
    * Leave a comment in the code for the author, e.g. 'Consider refactoring using helper methods'
    * Leave a comment on altered lines in the commit, explaining the reasons for alterations

2.  Comments in code:
    * The code should simple enough to self-explanatory, so you should not comment on **HOW** the code works
    * Comments can be added to to explain **WHY** this code is here and is doing what it is doing
    * Comments can also be used to leave a message for other developers, e.g. 'needs refactoring', 'will be replaced',  etc.
    * Comments should be done in the following format: 
        - # Comment (general comment)
        - #TODO NS Comment (a personal todo, where NS = NameSurname initials)
        - #TODO Comment (anyone todo)

3.  When hardcoding test data, e.g. a parameter for a method call ( get :edit, id: **1** ) - leave a comment in the code, indicating that this hardcoded data is to be replaced.  
This comment is mainly for yourself, but for others too, in case you forget to remove the hardcoded data.