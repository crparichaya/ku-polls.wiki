## Goal
The aim of iteration2 is to enhance the navigation and page layout, and also add an end date. Moreover, this iteration also adds some valuable methods and externalizes configuration data for security and portability.

## Features
1. In the Question class, add an end_date attribute that is the ending date for voting.
2. Visitors to view results without voting.
3. In Question class has two more methods: 

  ``is_published`` returns True if the current date is on or after the question’s publication date. Use local date/time, not UTC!

  ``can_vote`` returns True if voting is allowed for this question

## Retrospective Summary

> Review your work and what you learned about applying a process and/or technology.

> Summarize what you learned here. This is a reminder to yourself and aid other students.