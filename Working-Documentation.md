## Sprint 0 - Setup
**Goal of the sprint:** 
We wanted to have squeak setup on all of our machines, find out which API to use and how and have our Github Repo with the Project in place.

**What we accomplished during the sprint:**
We found a API that we wanted to use and informed ourselfs about the endpoint and the structure of the returned JSON. We also talked about some code idiomes that we wanted to follow and generally code styling that all of us are on the same page. Also we talked about this github Repo and how we want to take care of it aas well as the workflow.

**What worked well:**
Everyone was set up and just few squeak issues followed and we all had a clear understanding of styling and workflow.

**Where we had difficulties during the sprint:**
During the sprint not so much but on hindsight we should have investigated the JSON a bit more so we could have been aware of some of the problems aleady and prevent them by including that info in our decision of the projects architecture.

**What we learned:**
We learned that for us a well kept github is important for all of us to check out the direction where we are going, what is going on currently and the state of everyone and mainly check on work others did also with the idea of becomming legacy code. Also we want to have a clear understanding what the ticket that we are currently working on intales and requires.

## Sprint 1 - Coding
**Goal of the sprint:** 
Unify our ideas about the projects architecture and implement first backend logic and create an emtpy Widget dummy.

**What we accomplished during the sprint:** 
We talked about or views on the architecture and agreed on a architecture. Also we created the API wrapper that is used for our data pulling, the Parser that creates Smalltalk objects from the given JSON and a wrapper that sits on top of both and provides the canteens and returns all meals for today in a combined function. Also we had an empty dumme for the widget.

**What worked well:**
We had a efficient way of working since we talked about architecture before hand and completed basicly what we set out to do.

**Where we had difficulties during the sprint:**
The Wrapper combining the functionality of the two other tickets was quite hard to implement since it had dependencies that werent there yet. Also we created overhead to the next sprint since we wanted a refined review system taking extra time.

**What we learned:** 
Firstly we need to speed up our review process but most importantly we actually need to block tickets that require some other ticket to be done before.

## Sprint 2 - Coding
**Goal of the sprint:** 
Display the given data and have a scrollbar that goes along with it as well as a dockingbar item that can open that widget.

**What we accomplished during the sprint:**
We worked a long time on reviews from the last sprint and merging, etc. Meaning the time for the sprint was not as much as we anticipated. Still we managed to implement the data display inside of a scrollable Pane meaning we still reached our goal but left refinement and reviewing to the next sprint unfortunatly.

**What worked well:** 
We smartly decided to implement the dummy beforehand to not again walk into the dependency issue. Also we did pair programming meaning going forward everyone kind of knew where their future tickets align and need to connect to and also everyone had a say in one of the most important design decisions.

**Where we had difficulties during the sprint:**
The display data was one ticket which meant that the people not working on it since they were kinda staled because it was our big focus on the sprint and they could only do minor little task which meant not as efficient work.

**What we learned:**
If we have a big ticket that concerns many people, we need to have clear cuts between the tickets that belong to the task and talk in the group what the best way of structuring them would be to avoid overlap and redundant work but also allow all people to work simultaneously.

## Sprint 3 - Coding
**Goal of the sprint:**
Firstly, we needed to work on the overhead that had built up from the past sprints. Then, do some bug fixing for minor issues and create a day navigation that allows the user to change the day. Also, we wanted a preference option that can toggle the dockingbar item. Add a euro sign that follows the price and make the text and position dependent on the scaling factor, as well as disable any kind of scaling of the widget to prevent unwanted behavior. This includes removing the maximize button and disabling the halo resizing button.

**What we accomplished during the sprint:**
We managed to implement a preference option that can toggle the dockingbar item. We added a euro sign that follows the price and made the text and position dependent on the scaling factor. We have actively enabled scaling because we found an easy way to do so and considered it nicer for the user.

**What worked well:**
The communication with the teaching chair worked very well. With their help we were able to easily implement the scaling of the widget.

**Where we had difficulties during the sprint:**
Adding the Euro sign was unexpectedly difficult because we needed to create an entirely new font. But when setting it as a fallback font, every character that the default font couldn't display defaulted to a Euro sign.

**What we learned:**
We learned that the scope of one ticket might get extraordinarily bigger than expected, as this happened with the seemingly easy ticket of adding the Euro font and the ticket for removing the resizing.


## Sprint 4 - Presentation
**Goal of the sprint:**
For the upcoming sprint, we aim to achieve several important goals. First, we will create and practice a comprehensive project presentation to ensure clear and effective communication of our progress and objectives. Additionally, we will implement a toggle feature that allows users to easily switch between dinner and lunch options, enhancing the overall user experience. Handling network errors is another key focus, as we will implement robust error-handling mechanisms to improve the reliability and stability of our application. To maintain high-quality coding practices, we will standardize bracket code conventions across the codebase, ensuring consistency and readability. Lastly, we will fix any existing alignment bugs to ensure a polished and professional interface.

**What we accomplished during the sprint:**
During the sprint, we successfully accomplished all our goals. We created and practiced a comprehensive project presentation, implemented a toggle feature for switching between dinner and lunch options, and developed robust error-handling mechanisms for network errors. We standardized bracket code conventions across the codebase and fixed all existing alignment bugs.

**What worked well:**
Creating a PowerPoint presentation together worked pretty well. We also had no problems assigning the topics of the presentation to the speaker. 

**Where we had difficulties during the sprint:**
We aren't always able to decide uniformly which observation, slide, or diagram to include in our presentation. Also we overshot for the dimensions of the presentation doing more work than neccessary and having to cut back eventually.

**What we learned:**
We learned how to create a group presentation for presenting the process of software development. Also we looked deper into diffrent ways of error handling in our environment and also what could cause them.

## Sprint 5 - Coding
**Goal of the sprint:**
The goal of the current software engineering sprint is to finalize the presentation for our upcoming tutor meeting, ensuring that all key points and visuals are polished and ready. Additionally, the team will focus on minor bug fixes to improve the overall stability and performance of the application. A crucial feature to be integrated during this sprint is the "Food Favourites" functionality, which will allow users to save and easily access their preferred food items, enhancing the user experience and personalization aspects of our software. Also we changes some classes to morphs to better display them and have more sensical dependencies.

**What we accomplished during the sprint:**
We were able to achive all of our sprint goals and held the presentation in this week.

**What worked well:**
In this sprint, the implementation of the "Food Favourites" feature was completed smoothly, with the team successfully integrating it into the application without major issues. The polishing of the presentation also went exceptionally well, resulting in a professional and engaging final product. Additionally, the collaboration and communication within the team were outstanding, contributing to the overall efficiency and success of the sprint.

**Where we had difficulties during the sprint:**
We encountered difficulties with the presentation, as it did not go as smoothly as planned, causing some setbacks. The unexpected challenges with the presentation consumed more time than anticipated, leaving us with less time for actual coding tasks. Consequently, this time crunch affected our ability to address some other issues. Also we weren't able to portray the full potential and benefits of our process.

**What we learned:**
We have learned that certain parts of our process were surprisingly more susceptible to criticism, highlighting areas for improvement. Additionally, we realized that having too many slides in the presentation diluted our key messages and overwhelmed the audience.

## Sprint 6 - Coding
**Goal of the sprint:**
The goal of the upcoming sprint is to enhance our application's functionality and scalability. We will focus on implementing a setup screen to streamline the initial user experience, along with integrating price settings to allow users to customize their preferences. Additionally, we will begin the foundational work on the backend to support the inclusion of other cities in our widget, expanding the app's geographical reach and usability.

**What we accomplished during the sprint:**
During this sprint, we successfully implemented the setup screen, providing users with a smoother and more intuitive initial experience. We also integrated the price settings feature, allowing users to customize their preferences effectively. Furthermore, we laid the groundwork for the backend to support the inclusion of other cities in our widget, marking a significant step towards expanding the app's geographical capabilities.

**What worked well:**
What went well in this sprint was the effective communication with the customer, which helped clarify the project scope and ensure alignment with their expectations. Additionally, our strategy of splitting the tickets to work in parallel significantly boosted our productivity and allowed us to meet our goals efficiently.

**Where we had difficulties during the sprint:**
What did not go well in this sprint was the uncertainty regarding the overall look of the User Interface, which caused delays and required additional revisions. Moreover, the effort we put into achieving a simple design was more time-consuming than anticipated, impacting our ability to complete other planned tasks.

**What we learned:**
We learned the importance of effectively incorporating feedback from presentations and customer input to refine our development process and meet expectations more accurately. Additionally, we gained valuable insights into properly integrating XP practices, which enhanced our collaboration and efficiency in future sprints.

## Sprint 7 - Coding
**Goal of the sprint:**
The goal of the upcoming sprint is to enhance the reliability and functionality of our application. We will adapt our tests to cover the new features and changes, ensuring robust quality assurance. Additionally, the sprint will focus on fixing existing bugs and completing the implementation of the city-switching functionality, enabling users to seamlessly switch between different cities within the app.

**What we accomplished during the sprint:**
We were able to achive all of our sprint goals and to be in time and had a short review time.

**What worked well:**
What went well in this sprint was the merging process, which was smooth and efficient due to our well-structured reviewing process. The review process itself was highly effective, benefiting from the improvements and lessons learned in previous sprints. This structured approach ensured that changes were seamlessly integrated and maintained high-quality standards across the codebase.

**Where we had difficulties during the sprint:**
Because of our well-structured reviewing process, there were no major difficulties.

**What we learned:**
Generally time spend in the beginning, concerning our process, payed out in the end and saved us lots of time.

## Sprint 8 - Final
**Goal of the sprint:**
The goal of the upcoming sprint is to finalize our project for submission and evaluation, ensuring all features and requirements are fully implemented and functional. We will also focus on updating our GitHub repository and wiki to provide comprehensive documentation, making sure the project is well-documented and easy to maintain for future developers. By ensuring our codebase and documentation are up-to-date and well-organized, we aim to leave a robust legacy for the project.

**What we accomplished during the sprint:**
We finished our project.

**What worked well:**
What went well in this sprint was that we finished our tasks on time and even had some time remaining for additional polishing and verification.

**Where we had difficulties during the sprint:**
What didn't go well in this sprint was the uncertainty about whether to prioritize the exam or the code, which led to us not fully focusing on the coding tasks.

**What we learned:**
We learned that we should sometimes focus more on the process rather than just on the code to ensure a more structured and efficient workflow.

