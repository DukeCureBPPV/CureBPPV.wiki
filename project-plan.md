<sub><sup>CureBPPV, built by BPPV Team (Grayson, Keping, and Yilin), for Kristal Riska</sup></sub>

## Team Roles

We plan that team members rotate their roles during the process, so that all of us can have complete experiences about all aspects of product development.

1. Sprint 1 Pretotype, deadline: Sept 20th
 *  Yilin Gao: Quality Assurance Lead
 *  Grayson Wise: Business Analyst
 *  Keping Wang: Project Manager, Technical Lead

2. Sprint 2 Prototype, deadline: Oct 4th
 * Yilin Gao: Technical Lead
 * Grayson Wise: Project Manager, Quality Assurance Lead
 * Keping Wang: Business Analyst

3. Sprint 3 Baseline, deadline: Oct 25th
 * Yilin Gao: Business Analyst, Project Manager
 * Grayson Wise: Technical Lead
 * Keping Wang: Quality Assurance Lead

4. Sprint 4 Alpha, deadline: Nov 8th
 * Yilin Gao: Business Analyst, Technical Lead
 * Grayson Wise: Quality Assurance Lead
 * Keping Wang: Project Manager

5. Sprint 5 Beta, deadline: Nov 29th
 * Yilin Gao: Technical Lead
 * Grayson Wise: Project Manager
 * Keping Wang: Quality Assurance Lead, Business Analyst

6. Sprint 6 Release, deadline: Dec 11th
 * Yilin Gao: Quality Assurance Lead, Business Analyst 
 * Grayson Wise: Project Manager
 * Keping Wang: Technical Lead

## A list of things to do for the project

1. Establish the navigation structure of the treatment part:
  1.  First time of using: pop-up disclaimer. How to recognize if it is the first time to use the app on the phone?
  2. Introduction page: maneuver video, left/right button. The video requires a video player, allowing for start/pause, full screen, and replay.
  3. Maneuver step one: text instructions, animation showing real-time position, sound assistance, progress bar, visual effect for correct/wrong positions, restart (go back to the introduction page) button
  4. Maneuver step two: same as step one, except for the correct positions and maneuver time are different
  5. Maneuver step three: same as steps one and two, except for the correct positions and maneuver are different
  6. It is possible to add voice guidance/sound assistance in all pages here (the introduction, maneuver steps). For example, when the user enters the introduction page, a voice message like “Welcome to CureBPPV, now let’s watch a short video to get familiar with the maneuver steps”. When the user after watching the video, a voice message like “After watching the video, let’s choose which side you need to treat”. During a 30-second maneuver step, after 20 seconds, a voice message says “only 10 seconds left”.
  7. Note that between the three steps, the user can only go back to the introduction page to stop the maneuver completely, not go back to previous steps. So the program should prohibit any kind of sliding between pages during the maneuver. How to design a reasonable and good-looking navigation effect?
  8. Maneuver end page: text notice of finishing, a button to go back to the introduction page
2. Add basic position tracking
3. Refine position tracking as accurate as possible
4. How to use 2D or 3D graphics (animations) to guide the user to move his head (and body) to the correct position and orientation, in an intuitive way (especially for old age users).
5. Add survey into the navigation structure
  1. Survey is parallel to the treatment part in the navigation structure. Some internal variables (stored in the disk of the phone, not RAM) will keep track of: 1) if the user has finished the treatment, 2) the last time that the user finishes the treatment. Once the user has finished the treatment, there will be a “survey” part shown in the project menu. If the current time is not 24 hours later than the tracked treatment time, the survey part is invalid for the user to operate on. After 24 hours, the user can take the survey.
  2. One day after the user performs the treatment, he will receive a notice from the app, asking him to take a followup survey. Study how to send the notification from the app to the phone.
  3. After the user starts the survey process, he will see one to multiple survey questions (depending on the type of question) on each page. There will be multiple pages for all survey questions. Once he enters all answers and clicks the “next” button, the page for the next batch of questions will show up and replace the old one. 
  4. During the survey process, the user can go back to previous question pages to revise their answers. So there is a “previous” button on each page to fulfill this function.
All user inputs are stored in the memory that the app uses, and in terms of programming, stored in the Redux store of the app. Once the user finishes all questions, the app dispatches a single call to send all data to the REDCap database. Because of the security requirement, we cannot store the user inputs in an intermediary server.
  5. There can be different types of questions: single-choice, multiple-choice, scaling, text answers. So our program needs to build one general component for each type, while the styling for all components should be consistent.
6. Get all required data (video, animation, disclaimer contents, survey question, database access) and replace the dummy data in the project
7. Add consistent styles to the entire product.
  1. Make the design clean and easy to navigate
  2. The focus has to be on simplicity, as the users of this app will be very dizzy while they use it and need to get to the treatment quickly
8.  Test the product on users. Gather feedback and make revisions accordingly.

## Sprint Plan

Based on the previous list of todos, we separate tasks into each sprint.

1. Sprint 1 Pretotype, deadline: Sept 20th
  * (done) Basic position/orientation tracking
  * (done) Interface for treatment timing steps

2. Sprint 2 Prototype, deadline: Oct 4th
  * Progress through all treatment steps, with (dummy) texts, sound effects -- 3
  * Add the survey link functionality -- 2
  * Redesign the rotating square interface, with some visual effects -- 10
  * (done) Correct position/orientation tracking
  * Set correct parameters for each treatment step -- 3
  * Add SetInitialOrientationPage with just a coarse orientation -- 7
  * Test on the client, gather her feedback -- 1
  * Research on iOS UI design guidelines, find the inapproriate parts in our design, and make improvement suggestions -- 4
  * Grayson does a spike in React Native to learn the IDE and the basics of the language, the spike app will replicate the first page of the real BPPV app -- 5

3. Sprint 3 Baseline, deadline: Oct 25th
  * Replace basic text with stylized text and buttons -- 3
  * Video on the main page of the app, with the player -- 2
  * Replace all dummy information with the correct info: video, images, disclaimer, sound -- 4
  * Research how to put our app to the Apple App Store and Android Play Store -- 5
  * Test on the client, gather her feedback, and should form an agreement with the client for existing functionality, so that to move on to client user testing -- 2
  * Submit to the app store (so that we can test the app on more client users easily) -- 3

4. Sprint 4 Alpha, deadline: Nov 8th
  * Submit to the Android app store -- 3
  * Test on client users by having them download the app from the app store, figure out which parts need to be revised -- 3

5. Sprint 5 Beta, deadline: Nov 29th
  * Keep doing client user testing, and make -- 3
  * changes according to user feedbacks -- 3
  * Do more advanced styling work -- 4

6. Sprint 6 Release, deadline: Dec 11th
  * Keep doing client user testing, and make minor changes -- 2
  * Finalize the product document -- 20


## User Stories

1. Simple
 * As a patient, I want a simple interface so that I can get to the treatment quickly

2. Accurate
 * As a patient, I want an accurate algorithm so that I know my head is in the right position

3. Feedback
 * As a patient, I want audio and visual feedback throughout the treatment so that I am informed about what I am doing correctly and incorrectly

4. Survey
 * As a doctor, I want the patient to have access to a survey so that I can make sure the app is working to treat their BPPV

5. Introduction
 * As a patient, I want to see a video about the treatment at the beginning of the app, so as to familiarize myself with the procedure
