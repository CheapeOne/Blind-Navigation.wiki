# Welcome to the Blind-Navigation wiki!
by Christopher Cheape and Spencer Powell

Our goal is to create an audio only GPS interface. This would be useful for people who are blind, as well as sighted people who don’t want to have to stare at their phone to get around and instead just use earbuds. 

<img src="http://i.imgur.com/JeRMEbm.png" width=300/> 

### Evaluation

Our evaluation consisted of discount usability tests, followed by a short questionnaire. We tested five users on our prototype, 4 men and 1 woman, all college students, and all sighted. We took each user and sat them down with our prototype, giving them no prior knowledge other than the general idea of what it was supposed to do. We then had each user perform the following tasks:

1. Reset the Settings
2. Get Directions
3. Save a Location
4. Save a Friend
5. Get Directions to the previously saved friend

One of us told the user what to do, and recorded the time it took to complete the task. This was compared with the amount of time an ‘expert’ (ourselves) took to complete the same task. The other one of us recorded the number of swipes / taps the task took. This was similarly compared to the optimal amount, and gave an idea of how much the user ‘explored’ the menus. Our goal with these tasks was to choose a set of them that allowed the user to visit most every menu. That way, we could analyze the results of each task and improve specific parts of the interface.

The second part of our evaluation was a short 6 question questionnaire. We kept these questions broad to just get the user’s thoughts. We chose not to include likert scales for any of our questions, as people’s ‘rating scales’ differ from person to person. Feedback on improvements etc. was more valuable. These were the questions:

What did you find most frustrating our product?
What features would you like to be added?
What do you like best about our product?
Do you think this could be beneficial for users who are visually impaired?
Do you think this could be beneficial for users without a visual impairment?
Any other comments on potential improvements?

### Results

Here are the quantitative results of our testing, including average time per task, average number of actions per task, and average task success rate. We decided to record success rate after the fact as a few of our tests resulted in the user not completing the task at all, which is useful data:

<img src="http://i.imgur.com/qtUHQ2a.png" width=500/> 
<img src="http://i.imgur.com/ZoPJzOt.png" width=500/>
<img src="http://i.imgur.com/2PRxa3L.png" width=500/>

As for the questionnaire, those results are a little harder to present. Here are the general responses per question:

1. The most common issue was the learning curve, and not being used to an audio only interface.
2. 3 of the 5 responders suggested adding a ‘main menu’ announcement as feedback, as it was unclear what had happened when they chose to ‘undo’ an action. 
3. Most commented on the simplicity being what they liked best.
4. Generally agreed that yes it may be useful for visually impaired people, though not with confidence (as we were unable to test someone who is blind).
5. This response was more mixed, some questioned why one would use this app when other visual apps were available.
6. No other comments.

### Discussion and Analysis of Results

The first graph represents the time it took for users to complete each task.  The blue bars represent the average time it took the users to complete each task.  This was determined by taking the results of each of the five users for each task and dividing the sum of those times by five.  The red bars represent the optimal time it would take to complete the task for a user that is familiar with the system.  We found these times by executing the tasks ourselves at a brisk pace.  There was a very large discrepancy between the average time on task one (27 seconds) and the optimal time (5 seconds) it took to complete task one.  This large discrepancy is partially due to the initial learning curve of using our prototype.  After the first task is completed, the average times decrease pretty significantly, but there still seems to be a significant gap between the users’ average times and the optimal times.  

The second graph represents the number of actions it takes to complete a certain task.  Again, the blue bars represent the average number of actions for users to complete the task, and the red bars represent the optimal number of actions it would take to complete the task.  The users’ number of actions was significantly higher than the optimal on all five tasks.  

The third graph represents the average success rates of the users that were tested.  Tasks one, three, and four had 100% success rates.  However, task two had a 40% success rate and task five had an 80% success rate.

### Implications of the Results with respect to Design

The results of our testing was very informative.  In short, it helped us realize that we have a lot of improvements to make.  However, there were a few main take aways that we got from our results.  The first take away was that swiping down was actually the cognitive mapping for ‘forward’ in the list instead of the swiping up motion that we had implemented.  The second finding was that users wanted feedback for what menu level the user was on.  Three of the five responders suggested adding a ‘main menu’ announcement as feedback, as it was unclear what had happened when they chose to ‘undo’ an action.  The third main takeaway from our results is that ‘Manage Locations was confused with ‘Get Directions’.  Lastly, from observing users we discovered that most of them were hoping that they could go to a location immediately after saving it.   

### Description of prototype design improvements 

The implications of the results from our testing revealed the need for improvements.  There are four main improvements that we came up with which are directly related to the four main issues that we discovered from our test results.  The first improvement we want to make is to switch the swiping direction to be more consistent with other apps and thus more consistent with the cognitive mapping.  If we continued using the up and down swipes, we would change the menu structure so that a downward swipe correlates with moving to the next menu item.  We also considered simply changing the swipe motions to left and right, which would make more sense in the context of a mobile app.  The second improvement we want to make is to have the menu name read to the user, such as ‘Main Menu’.  This would give users more feedback and reduce both the gulf of execution and the gulf of evaluation.  Thirdly, we discussed changing the naming from ‘Add Location’ and ‘Add Friend’ to ‘Save Location’ and ‘Save Friend’.  This is something that seemed to confuse the users and we feel that ‘save’ better represents what the user is actually doing.  Finally, we would like to ask the user if they want directions to a location immediately after saving it.  We also would ask users if they want to save a location the first time they get directions to that location.
