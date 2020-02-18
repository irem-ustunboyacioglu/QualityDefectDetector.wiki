## Glossary

* **Well-formed:_** _A user story includes at least a role and a means_
* **_Atomic:_** _A user story expresses a requirement for exactly one feature_
* **_Conceptually sound:_** _The means expresses a feature and the ends expresses a rationale_
* **_Minimal:_** _A user story contains nothing more than role, means, and ends_ 
* **_Problem-oriented:_** _A user story only specifies the problem, not the solution to it_
* **_Unambiguous:_** _A user story avoids terms or abstractions that lead to multiple interpretations_
* **_Conflict-free:_** _A user story should not be inconsistent with any other user story_
* **_Pragmatic:_** _Full sentence A user story is a well-formed full sentence_
* **_Estimable:_** _A story does not denote a coarse-grained requirement that is difficult to plan and prioritize_
* **_Unique:_** _Every user story is unique, duplicates are avoided_
* **_Uniform:_** _All user stories in a specification employ the same template_
* **_Independent:_** _The user story is self-contained and has no inherent dependencies on other stories_
* **_Complete:_** _Implementing a set of user stories creates a feature-complete application, no steps are missing_

## Functional Requirements
* ### 1. User Requirements
  * **1.1.**  Users shall be able to upload user stories as excel files.
  * **1.2.**  Users shall be able to download results of user stories as excel files.
  * **1.3.**  Users shall be able to write a user story to check its quality defects.
  * **1.4.**  Users shall be able to select a format for the detection algorithm.

* ### 2. System Requirements
  * **2.1 Quality Criteria**
    * **2.1.1.**  The system shall be able to check whether the given user story is well-formed.
    * **2.1.2.**  The system shall be able to check whether the given user story is atomic.
    * **2.1.3.**  The system shall be able to check whether the given user story is minimal.
    * **2.1.4.**  The system shall be able to check whether the given user story is conceptually sound.
    * **2.1.5.**  The system shall be able to check whether the given user story is problem-oriented.
    * **2.1.6.**  The system shall be able to check whether the given user story is unambiguous.
    * **2.1.7.**  The system shall be able to check whether the given user story is conflict-free.
    * **2.1.8.**  The system shall be able to check whether the given user story is full-sentence.
    * **2.1.9.**  The system shall be able to check whether the given user story is estimable.
    * **2.1.10.** The system shall be able to check whether the given user story is unique.
    * **2.1.11.** The system shall be able to check whether the given user story is uniform.
    * **2.1.12.** The system shall be able to check whether the given user story is independent.
    * **2.1.13.** The system shall be able to check whether the given user story is complete.

  * **2.2 Recommendation**
    * **2.2.1.**  System shall recommend corrections for the quality defects in a user story.

  * **2.3 Displaying Quality Defects**
    * **2.3.1.**  System shall display the quality defects to the users with recommendations.


## Non-functional Requirements
* ### 1. Availability and Accessibility
  * **1.1.**  The application shall have a native web client.
  * **1.2.**  The application shall be deployable on a remote and manually configurable server.
  * **1.3.**  The application shall be available in Turkish.
  * **1.4.**  The system should be able to continue operating properly in the event of the failure.
  * **1.5.**  The number of system failures shall happen at most once in a year.
  * **1.6.**  The application shall support Chrome, Safari, Firefox, Internet Explorer browsers.


* ### 2. Performance
  * **2.1.**  The system shall respond to requests in 3 seconds.
  * **2.2.**  The system should be able to respond up to 1000 requests per second.