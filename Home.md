Welcome to the PokeGit wiki!

# Table of Contents
[Chapter 1](#headers)
[Chapter 2](#headers2)

<a name="headers"/>
#### Chapter 1 #####
Health Records System. To the users, we provide enhancements to the Food Diary system, which will allow users to track their entries more accurately, and visually consume nutritional information. To the developers, we provide a way to increase productivity by delivering improvements to the existing testing environment. Currently, it takes too long for JUnit tests to execute, and the mismatch of database engines may cause errors later on. Since HTTPUnit is becoming more and more outdated we also wish to convert these tests to a framework that provides more robustness and the ability to test javascript functionality.

&nbsp;

1.2 **Benefits.** &nbsp;Provide one paragraph on the benefits of your proposed system (the whole iTrust project) to your customer. &nbsp;Why would your customer want your system?

&nbsp;

As the focus on healthcare becomes increasingly centered around the nutritional needs of patients, healthcare providers and their patients need a better way to track their diet. We provide enhancements to the existing nutrition module that increases the user experience with their food diary, providing a means to filter their food diary by date or by a tag of the patient's choosing. These enhancements mean that healthcare professionals will gain a better overall view of a patient's diet, and allow patients to better communicate to their healthcare providers what their nutritional needs are.

&nbsp;

Enhancements to the database engine will allow the product to scale better as user population increases, and decreases the data center cost for running the iTrust application.

&nbsp;

Enhancements to the testing framework will allow developers to deliver a more stable product that is capable of more accurate self-testing during a burn-in phase.

&nbsp;

&nbsp;

**SPMP Section 2: &nbsp;Project Organization**

2.1 **Project Responsibilities** :

Team Leader: Nicholli Bernard

Development Engineer: Connor Reed

Planning Leader: Sally Ng

Quality Assurance Leader: Timothy Woods

&nbsp;

2.2 **Team Contract** : Define and list the rules for team interaction and participation that all team members agree to for the duration of the team project. The guidelines below are inspired by [http://math.arizona.edu/~kerimar/](http://math.arizona.edu/~kerimar/Team%20Contract.doc) [**Team**](http://math.arizona.edu/~kerimar/Team%20Contract.doc) [%20](http://math.arizona.edu/~kerimar/Team%20Contract.doc) [**Contract**](http://math.arizona.edu/~kerimar/Team%20Contract.doc) [.doc](http://math.arizona.edu/~kerimar/Team%20Contract.doc).

1. Team Procedures&nbsp;
  - Team meeting times&nbsp;
    1. Every Tuesday, 2:30pm-4:00pm in the same room, unless otherwise stated.&nbsp;
    2. Other meetings will be scheduled by the person leading it&nbsp;

  - Communication mediums and frequency (as needed)&nbsp;
    1. Emails &nbsp;
    2. HipChat&nbsp;
    3. During Lab on Thursday&nbsp;

  - Decision-making - who decides and do roles play a part?&nbsp;
    1. Roles play a part; person in that role would be in charge of that specific responsibility, otherwise majority vote&nbsp;

  - Agendas for meetings&nbsp;
    1. Agendas will be available midnight before on the CSC326 Project Document&nbsp;

  - Record keeping&nbsp;
    1. Will not be necessary during meetings, unless previously requested&nbsp;

2. Work Quality&nbsp;
  - Project Standards - what are the standards of quality for the team for code, tests, documentation, bug reports, and other deliverables&nbsp;
    1. Main branch should always be working. &nbsp;
    2. Branches should be specific to the feature being developed&nbsp;

  - Strategies - how will you ensure quality? Pair programming, inspection, peer-review, or something else?&nbsp;
    1. Git workflow&nbsp;
      1. Branch off of the main development branch&nbsp;
      2. Implement feature&nbsp;
      3. Commit, push, and create pull request to development branch&nbsp;
      4. As a team, review the code merging into development&nbsp;
      5. Ensure the development builds before merging into master&nbsp;
      6. Create another pull request from main development into master&nbsp;
      7. Merge into master&nbsp;

    2. Pair Programming as requested&nbsp;

3. Team Participation&nbsp;
  - Cooperation and equal distribution of tasks&nbsp;
    1. Whatever tasks is assigned to a team member must be agreed upon&nbsp;
    2. Equal distribution of the velocity of the sprint &nbsp;

  - Inclusiveness&nbsp;
    1. Everyone has an equal responsibility for the outcome and, hence, an equal voice. &nbsp;

  - Keeping on task&nbsp;
    1. Self-moderate, make sure the team stays relatively on topic&nbsp;

  - Leadership and roles&nbsp;
    1. Strict following the roles, each role lead is responsible for authoring their own work.&nbsp;

4. Accountability&nbsp;
  - What level of attendance and participation is expected for a team member?&nbsp;
    1. Everyone is expected to come to the weekly meeting but must notify at least 12-24 hours ahead of time if they cannot make it.&nbsp;

  - What level of responsibility is expected for a team member?&nbsp;
    1. All team members are expected to do their work.&nbsp;

  - What level of communication is expected for a team member?&nbsp;
    1. Respond to an email within 24 hours&nbsp;
    2. Appropriate communication channel for the content of the message&nbsp;

  - What level of commitment is expected for a team member?&nbsp;
    1. All team members are expected to do their work.&nbsp;

  - What actions should a team member take if they are unable to fulfill their commitments for a given week (or longer)?&nbsp;
    1. They should notify all team members that they are unable to complete their task, and offer to take another task on another sprint&nbsp;

5. Consequences for non-Participation&nbsp;
  - How will the team handle initial incidents of non-participation?&nbsp;
    1. Talk it out with the offending individual&nbsp;

  - How will the team handle multiple incidents of non-participation?&nbsp;
    1. Report offending individual to the TAs and Dr. E&nbsp;

  - What type of point infractions should extended non-participation incur? (The teaching staff will use this section of the document as a basis for grade modifications if they become necessary.)&nbsp;
    1. For extended non-participation (except in the case of necessary absence) team member(s) will be awarded points solely on the work they have completed, excluding work done by other team members.&nbsp;

6. Agreement - Each team member should sign the following (and we want a real signature, a photo of a signed document would work nicely. This can be attached to the electronic SPMP).&nbsp;
  - I participated in defining the team contract as stated above.&nbsp;
  - I agree that I am obligated to fulfill the terms of the contract.&nbsp;
  - I understand that if I do not fulfill the stated terms that the consequences for non-participation will be applied.&nbsp;
    1. 
&nbsp;

2.3 **Configuration Management Plan** :

1. What artifacts will be under "configuration management" meaning that you will track versions? All your code should be included but you may want to have other documents as well.&nbsp;
  1. Requirements document will be on the Wiki.&nbsp;
  2. RAF will also be on the Wiki.&nbsp;

2. What process must the group members follow to request that changes be made to the software?&nbsp;
  1. Make a merge request and everyone will review the code changes before merging to the main branch.&nbsp;

3. How files will be maintained such that two individuals are not making changes to the same files without being aware of the other's changes?&nbsp;
  1. Each member has their own development branch to avoid conflicts.&nbsp;

4. Who may access files and make changes?&nbsp;
  1. Changes by other people should be approved by the document author&nbsp;

&nbsp;

&nbsp;

**SPMP Section 3: &nbsp;Technical Plan**

**High-level iteration plan.** Make a plan which provides (1) an estimate of time\* for each use case; (2) your expected team velocity; and (3) schedules each of the use cases fairly evenly into one of the three iterations (Iterations 1, 2 plus the final product). Justify any big variations in workload by iteration (such as team members having exams, etc.)

As part of your plan, you should lay out GitHub Milestones for each task you will complete. You will use these Milestones to keep track of your progress and stay on schedule.

| Use Case Identifier | Feature Description | Estimated Time (Hrs) |
| --- | --- | --- |
| **[UC1.F1]** | Create a date filtering mechanism to filter on a single date | 2-3 |
| **[UC1.F2]** | Create a date filtering mechanism to filter on a start and end date | 4-6 |
| **[UC1.F3]** | Create a filtering mechanism to filter on a food tag | 4-6 |
| **[UC1.F4]** | The user may reselect the filter by clicking a "clear filter" button, and reselecting the filter | 1-2 |
| **[UC1.E1]** | Upon entering invalid values for date and/or food entry tags, the user is flagged with an error corresponding to the offending input | 1 |
| **[UC2.F1]** | Create a form that allows a user to input weight goals and other demographic information, and will create a nutrition plan based on their age, weigh
<a name="headers2"/>
#### Chapter 2 #####

