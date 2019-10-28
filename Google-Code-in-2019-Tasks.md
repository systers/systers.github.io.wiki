## Table of Contents
* [Expectations](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#expectations)
* [Types of Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#types-of-tasks)
* [Task Lifecycle](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#task-lifecycle)
* [Task Template](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#task-template)
* **Sample Tasks for GCI 2019**
  * [Coding Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#coding-tasks)
  * [Documentation/Training Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#documentationtraining-tasks)
  * [Outreach/Research Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#outreachresearch-tasks)
  * [Quality Assurance Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#quality-assurance-tasks)
  * [Design Tasks](https://github.com/systers/systers.github.io/wiki/Google-Code-in-2019-Tasks#design-tasks)

## Expectations
Google looks for:

* A mix of tasks across multiple categories. (Code, Documentation/Training, Outreach/Research, Quality Assurance, and Design)
* Tasks of appropriate scope, length, and complexity.
* Fully fleshed out descriptions with enough information to get started on.
* Clear and understandable descriptions and titles.
* Appropriate tags for searchability.

_It is possible to link to external resources for more detail, but the core task description must be on the contest website._

## Types of Tasks
Tasks are categorized with the following labels:

* **Code:** Tasks related to writing or refactoring code
* **Documentation/Training:** Tasks related to creating/editing documents and helping others learn more
* **Outreach/Research:** Tasks related to community management, outreach/marketing, or studying problems and recommending solutions
* **Quality Assurance:** Tasks related to testing and ensuring code is of high quality
* **Design:** Tasks related to user experience research or user interface design and interaction

## Task Lifecycle
1. Task is created by Mentors.
1. Admins review the task to see if it meets Syster's criteria.
1. Admins "publish" tasks that include all the minimum requirements or ask mentors to provide additional information that is needed.
1. Students search and look through a tasks list.
1. Students "claims" the task.
    * Student can only work on one task at a time until the mentor has accepted their work.
1. Students work on the task and submit their work. 
    * Student can ask guidance from mentors and other community members in the [Zulip chat](https://systers-opensource.zulipchat.com/).
    * Mentor messages occasionally on the task's dashboard to check on student’s progress.
1. Student submits their work for review.
1. Mentors evaluate the work.
    * Accept submission and "approve" the work.
        * Student finds next task.
        * Repeats from **step 5**.
    * Give clear feedback on the changes the student needs to make and then click "More Work Needed" button to alert the student on the review. 
        * Student incorporates feedback and re-submits.
        * Repeats from **step 8**.

_Note: After claiming the task in **step 5**, a student can choose to abandon a task at any time._


## Task Template

**Task Title**: Create a use case test of PowerUp.

**Task Description**

`**Prerequisite:**`
`Install PowerUp Android. || Install PowerUp iOS. || Install Adobe Photoshop. || Install PowerPoint.`

`**Steps:**`
`* Utilize resources below to learn about Use Case test.`
`* Create a diagram with PowerPoint using “Shapes.”`
`* Export the .ppt file.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Research Use Case tests at this [link](url).`

`**Work Submission:**`
`* Submit a screenshot of the running application with the time and date visible. || Create an issue with the label "Program: GCI" and attach steps to recreate the bug as well as a .GIF file to show the bug in the application. || Upload a PNG file in the comments section that follows the dimensions of the UI design files. || Create a PR.`

**Tags:**
* mentorship, kotlin (add any relevant tags, remove the ones that irrelevant)

**Categories:**
* Coding, Documentation/Training, Outreach/Research, Quality Assurance, Design (remove any that don't apply)

**Beginner Task (remove if it's not Beginner)**

<br>
<br>
<br>
<br>
<br>

## Coding Tasks
***
**Task Title**: Add at least 1 UI test for SignUpActivity

**Task Description**

`**Prerequisite:**`
`1. Install "Mentorship-Android" app and setup the project on your local machine.`
`2. Install Git`

`**Steps:**`
`1. Create a new branch in your fork to solve this issue.`
`2. Fix the issue.`
`3. Push all the changes to your new branch and create a pull request`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Issue link - https://github.com/systers/mentorship-android/issues`
`* Project link - https://github.com/systers/mentorship-android`

`**Work Submission:**`
`1. Submit a screenshot or GIF of the fixed issue in the PR description.`
`2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit.`
`3. Create a pull request and submit the link to the pull request here.`

**Tags:** android, kotlin, mentorship

**Category:** Coding

**Beginner Task**

***
**Task Title:** Add a NearMe Section for the Mentees to find and connectMentors available nearby. 

**Task Description:** 

`Show all the mentors available to a mentee by utilising of Geolocation API services. This would enable the mentees to find all the mentors available nearby. `
`[optionally] a notification can be sent out to the mentee if a new mentor is available in their locality.`

`**Prerequisite:**`
`1. Access to an Android Device 2. Setup "Mentorship System" project on your local machine. 3. Install Git`

`**Steps:**`
`1. Fork the project. 2. Create a new branch in your fork and implement this feature. 3. Push all the changes to your new branch and create a pull request to get it reviewed.`

`**Resources:**`
`* Below are some resources to help you get started:`
    `https://developers.google.com/maps/documentation/geolocation/intro`
    `https://hackernoon.com/a-comprehensive-beginners-guide-to-android-geolocation-tracking-52b1ff18552`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). `

`**Work Submission:**`
`* 1. Complete the required task and get it reviewed by the mentors. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request to submit your work.`

**Tags:** mentorship, android, geolocation 

**Categories:** Coding

***

**Task Title:** Notifications feature on Mentorship System

**Task Description:** 

`Notifications can be sent out in case of new mentorship acceptances or requests.`

`**Prerequisite:**`
`1. Access to an Android Device 2. Setup "Mentorship System" project on your local machine. 3. Install Git`

`**Steps:**`
`1. Fork the project. 2. Create a new branch in your fork and implement this feature. 3. Push all the changes to your new branch and create a pull request to get it reviewed.`

`**Resources:**`
`* Below are some resources to help you get started:`
    `https://developer.android.com/guide/topics/ui/notifiers/notifications`
    `https://developer.android.com/training/notify-user/build-notification`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). `

`**Work Submission:**`
`* 1. Complete the required task and get it reviewed by the mentors. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request to submit your work.`

**Tags:** mentorship, android, notifications 

**Categories:** Coding

***


**Task Title**: Combine 4 Get mentorship_relation endpoint into one in Mentorship Backend.

**Task Description:**

`**Prerequisite:**`
`- Setup the [mentorship-backend](https://github.com/systers/mentorship-backend) project locally, Read the [setup guide](https://github.com/systers/mentorship-backend#setup-and-run).`
`- Setup the [mentorship-android](https://github.com/systers/mentorship-android) project locally, Read the [setup guide](https://github.com/systers/mentorship-android#setting-up-the-project). Install the app on your device or run using an emulator.`
`- Create an account on the platform by registering [here](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/register).`
`- Read the [contributing guidelines](https://github.com/systers/mentorship-android#contributing)`

`**Steps:**`
`1. Check the responses of the following 4 endpoints which return a list of mentorship-relations.`
  `- [/mentorship_relations/](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/mentorship_relations)`
  `- [/mentorship_relations/current](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/mentorship_relations/current)`
  `- [/mentorship_relations/past](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/mentorship_relations/past)`
  `- [/mentorship_relations/pending](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/mentorship_relations/pending)`
`2. Combine these 4 into one **/mentorship_relations/**. The endpoint should accept query parameters in the URL and return the relations accordingly. eg`
 `- **/mentorship_relations/** - Should return all mentorship-relations`
 `- **/mentorship_relations/?relations=past**  - Should return past mentorship-relations`
 `- **/mentorship_relations/?relations=[past,current]**  - Should return past and current mentorship-relations`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Issue link - https://github.com/systers/mentorship-backend/issues/###`
`* Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:**`
`1. Submit a screenshot or GIF of the fixed issue in the PR description.`
`2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit.`
`3. Create a pull request and submit the link to the pull request here.`

**Tags**: python, flask, rest, http

**Category:** Coding

***

**Task Title**: Intercept 401 error using an okhttp3.Interceptor

**Task Description:**

`**Prerequisite:**`
`- Setup the [mentorship-backend](https://github.com/systers/mentorship-backend) project locally, Read the [setup guide](https://github.com/systers/mentorship-backend#setup-and-run).`
`- Setup the [mentorship-android](https://github.com/systers/mentorship-android) project locally, Read the [setup guide](https://github.com/systers/mentorship-android#setting-up-the-project). Install the app on your device or run using an emulator.`
`- Create an account on the platform by registering [here](http://systers-mentorship-dev.eu-central-1.elasticbeanstalk.com/register).`
`- Read the [contributing guidelines](https://github.com/systers/mentorship-android#contributing)`
`**Task description:**`
`1. When a request is made using an expired auth token, the server will send an error with code 401,`
`2. Write an interceptor that will intercept this error and does one of the following`
  `- Try to refresh the token`
  `- Logout the user`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Issue link - https://github.com/systers/mentorship-android/issues/###`
`* Project link - https://github.com/systers/mentorship-android`

`**Work Submission:**`
`1. Submit a screenshot or GIF of the fixed issue in the PR description.`
`2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit.`
`3. Create a pull request and submit the link to the pull request here.`

**Tags**: Android, okHTTP, REST, HTTP

**Category:** Coding

***

**Task Title**: Add single sign on flow for mentorship-system

**Task Description**:

`Almost all popular apps on the web allow single sign on flow. There is value in this for us as product as we don’t have to act as identity provider for our users. And there is value in this for users who don’t have remember additional passwords or maintain another account. We can also import user information from their apps, whether it is Facebook or Google or LinkedIn and use it to pre-fill some parts of the profile. We want to enable new login screen to have buttons for signing up using Facebook, Twitter, Linkedin and Google. We want access to their public profile including their name, email address, phone number and bio [mandatory] and their contacts/network [optional].`
`[Click here for more details.](https://docs.google.com/document/d/1pGPwoV6qGhJ3Vl4n2mFn5yBNeQtxFV4VG-wJDzmhpYg/)`

`**Prerequisite:** 1. Install "Mentorship-Backend" and "mentorship-Android:" app and setup the project on your local machine. 2. Install Git`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** python, kotlin, mentorship

**Category:** Coding

***

**Task Title**: Unavailable roles for a person should be greyed out when applying as mentor/mentee

**Task Description**:

`When a user clicks on another user's profile they can choose to mentor/apply to be a mentee for them even if it's an invalid option. Grey out the option not applicable.`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** python, mentorship

**Category:** Coding

***







## Documentation/Training Tasks
***
**Task Title**: Add screenshots of mentorship-android app in README.md file so that new contributors will get better understand the project.

**Task Description:**

`Prerequisite:`
`1. Access to an Android phone. `
`2. Download the [.apk file](https://github.com/systers/mentorship-android/blob/apk/app-debug.apk) for Mentorship System. - Install "Mentorship-Android" app and setup the project on your local machine.`
> `3. [Alternative] Install "Mentorship-Android" app and setup the project on your local machine.`

`**Steps:**`
`1. Fork the Systers' Mentorship System Android repo.`
`2. Add the images to your forked repo's README.md file.`
`3. Create a pull request to the main repo.`

> `**Alternative Solution**`
> `1. Create a new branch in your fork to solve this issue, name it "improvingDocumentation"`
> `2. Add screenshots of all the screens that are present in the app in the Screenshots heading in the README.md file`
> `3. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit.`
> `4. Push all the changes to your "improvingDocumentation" branch and create a pull request.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Project link - https://github.com/systers/mentorship-android`

`**Work Submission:**`
`* Link to the pull request that you created.`

**Tags:** documentation, no coding needed, android

**Category:** Documentation/Training, Outreach/Research

**Beginner**

***
**Task Title**: Create a "How To Setup" for Mentorship-System Backend on Windows.

**Task Description:**

`**Prerequisite:**`
`1. Laptop or PC that has Windows OS.`

`**Steps:**`
`1. Create a Google Doc.`
`2. Screenshot every step and write notes on the Google Doc.`
`3. Install Git.`
`4. Fork the Systers' Mentorship System Backend repo.`
`5. Run the application.`
`6. Add all of the details needed to set-up and run Mentorship System backend to the Google Doc.`

`**Resources**:`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:**`
`* Link to the Google Doc you created.`

**Tags:** documentation, no coding needed, guides

**Category:** Documentation/Training

**Beginner**

***
**Task Title**: Change user-specific values to general values in documentation.

**Task Description:**

`**Prerequisite:**`
`1. GitHub account.`
`2. Fork "Mentorship-Android" and "Mentorship-Backend" repos to your GitHub account.`

`**Steps:**`
`1. Create a new branch called "updatedValues".`
`2. Review the set-up documentations.`
`3. Identify any values are user specific. `
`4. Replace/edit them with generalized values and give information about them.`
`5. Merge your changes and submit a pull request to the Systers main repo.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Project link - [Mentorship-System Android](https://github.com/systers/mentorship-android), [Mentorship-System Backend](https://github.com/systers/mentorship-backend)`

`**Work Submission:**`
`* Link to the pull request that you created.`

**Tags:** documentation, no coding needed, android

**Category:** Documentation/Training

**Beginner**

***

**Task Title:** Add doc strings to mentorship-backend code

**Task Description:**

`**Prerequisite:** 1. Install "Mentorship-Backend" app and setup the project on your local machine. 2. Install Git`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend style Refer to this [guide](https://github.com/google/styleguide/blob/gh-pages/pyguide.md#38-comments-and-docstrings) for doc strings in python by Google.`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** python, mentorship

**Category:** Documentation/Training, Coding

**Beginner Task**

***





## Outreach/Research Tasks
***
**Task Title**: Write a blog about the importance on mentorship and why it is needed.

**Task Description:**

`**Prerequisite:**`
`1. Create a [Medium](https://medium.com) account.`

`**Steps:**`
`1. Research any articles about the effects of mentoring on [Google Scholar](https://scholar.google.com/).`
`2. Write about your thoughts on the articles you read and explain how mentoring could be important to you.`
`3. Publish the blog.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`

`**Work Submission:**`
`1. Link to your published blog post.`

**Tags:** outreach, no coding needed, mentorship

**Category:** Outreach/Research

**Beginner**

***
**Task Title**: Create a video on how to setup Mentorship Android Application.

**Task Description:**

`**Prerequisite:**`
`* Read about Mentorship System.`
`* Setup Mentorship Android application in your personal computer.`

`**Steps:**`
`* Create a video with all steps to follow in order setup Mentorship Android application.`
`* Upload the video to Youtube.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Read about Mentorship Android in the [GitHub wiki](https://github.com/systers/mentorship-android/wiki).`
`* Read about Mentorship Android in the [GitHub repo](https://github.com/systers/mentorship-android/).`

`**Work Submission:**`
`Submit the link of the published video to the dashboard.`

**Tags:** outreach, mentorship, video editing

**Category:** Outreach/Research, Documentation/Training

***

**Task Title**: Create a 'Frequently Asked Question' list for Mentorship System


**Task Description:**

`**Prerequisite:**`
`Knowledge on Mentorship System.`

`**Steps:**`
`Read about the Mentorship application.`
`List down 15 Frequently Asked Questions on Mentorship and its answers.`
`Include questions from the following areas,`
   `1. Functionality of Mentorship`
   `2. Target Audience`
   `3. Purpose of the application`
   `4. Systers organization`
   `5. GitHub details of Mentorship application`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Read about Mentorship Android in the [GitHub wiki](https://github.com/systers/mentorship-android/wiki).`
`* Read about Mentorship Android in the [GitHub repo](https://github.com/systers/mentorship-android/).`

`**Work Submission:**`
`Submit a .pdf or . docx file. You may provide a link to a Google Doc with the statements.`


**Tags:** outreach, no coding needed, mentorship

**Category:** Outreach/Research

**Beginner**
***

**Task Title**: Blog about your Google Code-in experience with Systers

**Task Description:**

`**Prerequisite:**`
`1. Create a [Medium](https://medium.com) account.`
`2. Must have completed at least 4 tasks with Systers.`

`**Steps:**`
`Think of experience gained during the competition.`
`Write it all down in a blog post.`
`Make to include details about,`
   `1. Systers organizations`
   `2. Summary on tasks completed`
   `3. Problems encountered`
   `4. Your learning outcomes`
`Publish the blog post on your Medium blog.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`

`**Work Submission:**`
`Submit the link to the published blog post to the dashboard.`

**Tags:** outreach, no coding needed, gci experience

**Category:** Outreach/Research

***









## Quality Assurance Tasks
***
**Task Title**: Add pylint to deploy script configuration for QA checks

**Task Description:**

`**Prerequisite:** 1. Install "Mentorship-Backend" app and setup the project on your local machine. 2. Install Git`
`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** python, mentorship

**Category:** Quality Assurance

**Beginner Task**

***

**Task Title**: Add tests for Revoking admin role API

**Task Description**:

`Have a test function for each of this cases:`
`* Revoking a user which is an admin, when the current user is an admin -> should receive a success message, and remove the admin status from the revoked user`
`* Revoking a user which is not an admin -> should receive a message indicating the user is not an admin`
`* Revoking a user as an admin, when the current user is not an admin -> should receive an error message`
`* Revoking a non-existent user -> should receive error message`
`* Revoke self the admin role, should only work if the user is not the only user`
`* Try using the API without sending authentication token -> should receive an error message`

`**Prerequisite:** 1. Install "Mentorship-Backend" app and setup the project on your local machine. 2. Install Git`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** python, mentorship

**Category:** Quality Assurance

**Beginner Task**

***

**Task Title:** Make the UI Compatible for different screen widths

**Task Description**

`**Prerequisite:** 1. Install "Mentorship-Android" app and setup the project on your local machine. 2. Install Git`

`**Steps:**`
`1. Create a new branch in your fork to solve this issue.`
`2. Recreate xml layout for standard android screen widths`
`3. Push all the changes to your new branch and create a pull request`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-android/issues * Project link - https://github.com/systers/mentorship-android`
`*[Material Design Guidelines](https://material.io/design/layout/responsive-layout-grid.html#columns-gutters-margins)`

`**Work Submission:** 1. Submit the screenshots of the screen created 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** android, kotlin, mentorship, xml

**Category:** Quality Assurance, Coding

***

**Task Title:** Add JUnit test for any one activity

**Task Description**

`**Prerequisite:** 1. Install "Mentorship-Android" app and setup the project on your local machine. 2. Install Git`

`**Steps:**`
`1. Create a new branch in your fork to solve this issue. 2.Create 3 different tests inside any one activity of your choice. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-android/issues * Project link - https://github.com/systers/mentorship-android`
`*[Official Documentation](https://developer.android.com/training/testing/unit-testing/local-unit-tests#kotlin)`

`**Work Submission:** 1. Submit a screenshot with the results of running tests as passed 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-android/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** android, kotlin, mentorship

**Category:** Quality Assurance

***

**Task Title**: Do a memory and CPU profile of different activity screens on mentorship system app

**Task Description**:

`Optimizing your app’s CPU usage has many advantages, such as providing a faster and smoother user experience and preserving device battery life. You can use the CPU Profiler to inspect your app’s CPU usage and thread activity in real time while interacting with your app, or you can inspect the details in recorded method traces, function traces, and system traces. Use Android Studio to profile CPU and memory usage.`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** design, no-coding-required, mentorship

**Category:** Quality Assurance

**Beginner Task**

***

**Task Title:** Complete a QoS(quality of service) evaluation of different mentorship system APIs

**Task Description:**

`Complete a stress test on mentorship-system APIs by doing 1000+ runs of each API and get numbers for reliability and performance`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** design, no-coding-required, mentorship

**Category:** Quality Assurance

***






## Design Tasks
***

**Task Title**: Create tutorial screens for Mentorship System.

`**Prerequisite**:`
`1. Access to an Android phone.`
`2. Download the [.apk file](https://github.com/systers/mentorship-android/blob/apk/app-debug.apk) for Mentorship System. - Install "Mentorship-Android" app and setup the project on your local machine.`
`3. [Alternative] Install "Mentorship-Android" app and setup the project on your local machine.`
`4. Access to a graphics editing software. (Nothing fancy required, Paint.NET is fine.)`

`**Steps:**`
`1. Review the application by exploring every screen.`
`2. Take screenshots of the Home page, Relations page, and one additional screen of your choice.`
`3. Edit each screen by adding text to explain what the screen displays.`
`4. Add any arrows/circles that help new users intuitively navigate the application.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`

`**Work Submission:**`
`* Upload your 3 edited .PNG or .JPG files to this task.`

**Tags:** documentation, no coding needed, android

**Category:** Design

**Beginner**

***

**Task Title:** Create a UI mock for how personal profiles should look like on mentorship-android

**Task Description:**

`We want to allow people to create their personal profiles for mentorship-android. Users should be able to select unique username/screen-name and profile picture and add a name, bio, location, birth date, website. Sample mock available here: https://docs.google.com/document/d/1r7Cu5nSOE-G7m7Ii4y-cxfKsIhRjXPelWrUDmzJSAL8/edit`

`**Prerequisite:** 1. Install Git`

`**Steps:** 1. Create a new branch in your fork to solve this issue. 2. Fix the issue. 3. Push all the changes to your new branch and create a pull request`

`**Resources:** * If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci). * Issue link - https://github.com/systers/mentorship-backend/issues * Project link - https://github.com/systers/mentorship-backend`

`**Work Submission:** 1. Submit a screenshot or GIF of the fixed issue in the PR description. 2. Follow [commit message style guidelines](https://github.com/systers/mentorship-backend/wiki/Commit-Message-Style-Guide) while adding message to commit. 3. Create a pull request and submit the link to the pull request here.`

**Tags:** design, no-coding-required, mentorship

**Category:** Design

**Beginner Task**

***

**Task Title:** Prepare a document to verify that the app adapts to different mobile screen sizes

**Task Description:**

`**Prerequisite:** `
`Install "Mentorship-Android" app and setup the project on your local machine.`

`**Steps:**`
`Run the application on multiple emulators and verify each screen in the application adapts to every screen size.`
`Include screenshots for each screen size per feature in tabular format.`
`The following are the details of columns in the table.`
`Column Names : | Screen Title | 240x320 | 240x432 | 480x800 | 1024x600 |`
`First column describes the screen title.`
`Second, third, fourth, fifth columns should contain the screenshots of the screens in respective sized emulators.`
`Highlight the row with different color if the screen doesn't adapt to different mobile screen sizes.`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`
`* Go through ReadME in https://github.com/systers/mentorship-android for installing and running the application.`

`**Work Submission:**`
`Link to the Google Doc or upload the documentation file to this dashboard.`

**Tags:** design, no-coding-required, mentorship, ui

**Category:** Design, Documentation/Training

***

**Task Title:** Create an app icon Mentorship System.

**Task Description:**

`**Prerequisite:**`
`1. Access to an Android phone.`
`2. Download the [.apk file](https://github.com/systers/mentorship-android/blob/apk/app-debug.apk) for Mentorship System. - Install "Mentorship-Android" app and setup the project on your local machine.`
`3. [Alternative] Install "Mentorship-Android" app and setup the project on your local machine.`
`4. Access to a digital graphics editing software.`

`**Steps:**`
`1. Review the application by exploring every screen.`
`2. Create 3 sketches about app icon designs.`
`3. Finalize the sketches with color and shading.`
`4. Save all 6 files (sketches and final, polished designs).`

`**Resources:**`
`* If you need help or get lost, post a response to our [questions topic](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci/topic/questions/near/179233258) in our [#gci stream](https://systers-opensource.zulipchat.com/#narrow/stream/212722-gci).`

`**Work Submission:**`
`* Upload your 6 .PNG or .JPG files to this task's dashboard.`

**Tags:** graphics, icon, no coding needed, android

**Category:** Design

***