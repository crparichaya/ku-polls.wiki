## Goal
The aim of iteration2 is to enhance the navigation and page layout, and also add an end date. Moreover, this iteration also adds some valuable methods and externalizes configuration data for security and portability.

## Features
* In the Question class, add an end_date attribute that is the ending date for voting.
* Visitor to view results without voting.
* In Question class has two more methods: 

  ``is_published`` returns True if the current date is on or after the question’s publication date. Use local date/time, not UTC!

  ``can_vote`` returns True if voting is allowed for this question