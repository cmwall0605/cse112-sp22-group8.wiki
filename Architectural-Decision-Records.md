# Architectural Decision Records (ADRs)
Architectural decision records (ADRs for short) are a form of documentation to demystify and clarify decisions made during the engineering process. They are a way for possibly contentious choices to be clarified so that people understand (though not necessarily agree) why a decision was made.
# 001 - Deployment
* Date: 04/29/22
* Status: COMPLETED

## Context and Problem Statement
We need a new remote server to support our website as GitHub pages is no longer acceptable based on the specs of our project. Primarily, we need to set up analytcs which means we must have a backend to set up error/data collection. Additionally, an independent deployment from GitHub would most likely provide faster speeds and more accomodations.

## Considered Options
* Option 1: **Firebase**
  * [+] Takes care of server side programming.
  * [+] Production ready NOSQL backend storage with GUI.
  * [+] Low Latency/Fast Connection
  * [+] Scalable
  * [-] Learning curve for scaling application/database/caching.
* Option 2: **Heroku**
  * [+] Beginner Friendly
  * [+] Built in CLI for interaction
  * [+] Coding Flexibility, especially with backend
  * [-] Requires In-depth knowledge to utilize the flexibility
  * [-] High Latency/Low Network Performance
  * [-] Limited query capabilities.
  * [-] Possible sync issues if project gets big.
  * 
* Option 3: **Netlify**
  * [+] Ease of Use Simplicity
  * [+] Fast Deployment
  * [+] Automatic Asset Optimization
  * [+] Automatic Continuous Deployment
  * [+] Built-in analytics
  * [+] Split Testing capabilities
  * [+] Builtin Login system
  * [+/-] Emphasis on static web hostin.
  * [-] Low Flexibility
  * [-] 
## Decision Outcome
**Chosen option:** Firebase
Firebase was chosen because of two main reasons. For one, many of the team members are already familiar with Firebase due to using it in the CSE134B project. The second was that it simplified the backend process by automating database features such as SQL so that they we could focus more on the system of analytics more so than having to deal with the overhead of setting up a backend database.

## Consequences
One consequence is that in order to use the firebase backend systems, we need to import some JS libraries for firebase compatability between the front end and backend. This might tie us to Firebase as a deployment server.

## Sources:
* https://gcpfirebase.com/firebase-vs-heroku/
* https://blog.logrocket.com/firebase-vs-netlify-which-one-is-right-for-you/
* https://stackshare.io/stackups/heroku-vs-netlify

# 002 - Trap Door
* Date: 05/06/22
* Status: COMPLETED

## Context and Problem Statement
* **Context:** When the user first enters the website, we should assume they have no recollection of what a pomodoro timer is. With this in mind, we know that the user may not know what settings they would initially want in a simplified sense of session lengths let alone if they want sessions to immediately bleed into breaks, or how many sessions it takes to get a long break.
* **Problem:** How should we present the settings menu to the user when they first enter. The functionality of the settings would remain the same, it would more so be the case of are certain settings being hidden in an advanced menu?

## Considered Options
* Option 1: No Trap Door
  * [+] Less work for the team to do to get a settings menu operational
  * [+] We don't run the risk of creating a ton of functionality that gets overlooked
* Option 1: Trap Door
  * [+] Casters to both noobs and pros. As someone initially enters the website, they don't want to dive right in. Over timer there is a want to customize their pomodoro timer regiment to fit their lifestyle.
  * [+] Separating the settings prevents people from getting confused and overwhelmed at first.
## Decision Outcome

**Chosen option:** Trap Door  
This is because this sort of system would give major accessibility points to our settings, allowing for noobs to feel comfortable with having a small range of options without overwhelming them. At the same time, experts can set up a customized experience for themselves without feeling constrained to simple options.

## Consequences
This means that many of the options should be hidden behind an advanced settings mode and possibly even going the route of having simple options like "Short/Medium/Long sessions & breaks". This would not need to have a lot of JS or even HTML changes, it would be more focused on the CSS/styling.

# 003 - Login
* Date: 05/06/22
* Status: COMPLETED

## Context and Problem Statement
* **Context:** When considering our audience, are they going to be mobile, and if so, are they going to want a unified task list where ever they go to?
* **Problem:**

## Considered Options
* Option 1 - Login
  * [+] Can have a unified task list and stats system
  * [+] A big bonus to analytics as we can associate data to an account.
  * [+] With Firebase, this system is mostly automated and security by Google.
* Option 2 - No Login
  * [+] We don't need to store emails and hashed passwords in our database which means we would be less of a target towards malicious users who would want access to this info. This means we would need an extra emphasis on security
  * [+] We can focus more on other features instead of focusing on making a secured login system
  
## Decision Outcome

**Chosen option:** No login  
This comes both as a way to curb feature creep as well as because the pros of a unified task list do not justify the possible downsides which is that people are now storing their sensitive info on our website, which means we have to be protective stewards of their info. 

## Consequences
We would need to keep in mind that with no login system, we would need an efficient way of analyzing people's time on the website.

# 004 - Timer System
* Date: 05/06/22
* Status: COMPLETED
## Context and Problem Statement
* **Context:** The landing page as it stands is very non-intuitive in terms of knowing what the website is. There is a task list, but it has no mention of the pomodoro timer.
* **Problem:** Should we make the main focus the pomodoro timer and have the task list as a secondary feature (as opposed to the task list being the landing page).

## Considered Options
* Option 1 - Timer Page as landing page
  * [+] The domain of the website (pomodoro timer) is better understood by the user.
  * [+] The flow of the website is more intuitive.
  * [+] The user can immediately start a timer and there is less inherent overhead to starting the process.
  * [-] The task list system is less emphasized which means an important feature of the pomodoro timer may be overlooked.
  
* Option 2 - Task list Page as landing page
  * [+] The pomodoro timer system is more rigorously followed as in the conventional pomodoo timer system, the user must create set of tasks and follow through with it.
  * [-] Does not give much away as to what the website actually does.
  
## Decision Outcome

**Chosen option:** Timer Page as landing page  
The timer page was chosen to give more freedom to how the user may want to do their sessions. Some people may honestly wish to work without the task list feature. Additionally, this allows for more understanding as to what the pomodoro timer is for noobs because landing on the timer page immediately tells you that this website is a stopwatch system, whereas the old system made it seem the main purpose of the website was to act as a task list manager.

## Consequences
A major change that needs to occur is that the landing page now needs to be the timer system instead of the task list page. This means we should add some way to get to the task list as well as the stats page from the timer. Also, there should be a way to get to the timer page from the stats page as well as the task list page without the use of selecting a task. A subtle change that will occur is that the timer should be able to start without a selected task.

# 005 - Stats
* Date: 05/06/22
* Status: COMPLETED

## Context and Problem Statement
* **Context:** The stats page is a little bland as it stands, as it only shows three statistics, the # of pomodoros completed, the average # of distractions per pomodoro and the success rate of pomodoros
* **Problem:** Should we renovate the stats page?

## Considered Options
* Option 1 - We should renovate the stats page
  * [+] The user may feel a better sense of accomplishment if we could provide more meaningful statistics to them. Could allow for more user retention as better statistics would provide the user with a better drive to maintain good stats.
  * [+] Gives us an inherent boost in analytics as we can collect this info.
  * [+] Distraction tracking as it exists is in of itself a distraction, which could make our app self-destructive to the goals of the pomodoro timer. Would be good to improve this statistical feature
* Option 2 - We should not renovate the stats page
  * [+] An extra feature we would need to implement
  * [+] The stats page already works and while it may be a bit rough around the edges, so long as we can polish it up and make it a bit more stylish, it still serves its purpose.
  * [+] We can still collect the statistics from what we currently have as a stats page so the utility to analytics from renovation isn't as crazy as first thought.

## Decision Outcome

**Chosen option:** We should not renovate the stats page  
This comes from the fact that the stats page is already a functional part of the website, so when considering that we have a limited amount of resources to allocate to each new implementation, it would be best to focus on something that needs more love and attention.

## Consequences
While no renovations will be made to the stats system, there is still room for minor bug fixes and polish. There are certain bugs like the failure rate that can be solved that, while not constituting a whole renovation, will improve the quality.

# 006 - Notes
* Date: 05/06/22
* Status: COMPLETED

## Context and Problem Statement
* **Context:** When bringing up the issue of notes, we noticed that is does not serve a major purpose in the current system nor does it feel like it has a presence on the website. There were a couple options as to what we should do with it to provide a better experience for the user.
* **Problem:** What should we do with the notes system?

## Considered Options
* Option 1 - Keep it as is
  * [+] The current system, while crude, is a faithful adaptation to the principles of the pomodoro timer system, which states that the user should be able to write down notes for their assignment, but should only be able to do so before they begin their first session on the task.
  * [-] While it is traditional, it also seems to be generally under-utilized, skipped over since most people don't seem to get anything out of it.
* Option 2 - Remove it entirely
  * [+] Since it doesn't seem to have a meaningful impact on the server, it would be less visual and functional clutter for the user to wade through if we just removed it.
  * [-] A big part of the pomodoro timer process is that notes are taken about the task before hand (and only before the task is started).
* Option 3 - Renovate so that it is always available to the user even during a session
  * [+] This would allow for the user to write down notes they would want to take during the session (i.e. a distraction they want to mention or a new revelation in the task at hand).
  * [-] Could be a major distraction for the user which would defeat the purpose of a study aid like our pomodoro timer.
## Decision Outcome

**Chosen option:** A mixture of option 2 and 3.  
We felt the notes could follow the same path as the trap door mentality, where we have it enabled for starters, and it can be disabled for those who would rather not have it there. That way we can cater to both sides of the spectrum, those who would feel that the notes would boost their performance as well as those who feel it is nothing more than a distraction. Additionally, we felt that if it is enabled, it should be present both in the task list as well as the timer, always available to be edited.


## Consequences
This is another extension of the trap door options we have so that is something important to keep in mind. Realistically, the change could be a mere swap in style where the notes are either hidden or they are not. Additionally, we may need to set up some tutorialization for the user.

# 007 - Tutorialization
* Date: 05/06/22
* Status: COMPLETED

## Context and Problem Statement
* **Context:** The pomodoro process is a very involved process that some users might not be able to pick up on their own without some guidance, which is why we are considering 
* **Problem:** Should we add tutorials to our website to help guide the user through the pomodoro process.

## Considered Options
* Option 1 - Add tutorials
  * [+] The pomodoro process might be lost on some users so it would be a straightforward way of getting people to understand how to use our website.
  * [+] More nuanced features of the website would not be lost on users since we could point them out with some tutorial, ensuring all the content is provided to the user which will clear confusions as to the layout of the website
* Option 1 - Don't add tutorials
  * [+] May be an intrusive and abrasive way of getting people accustomed to the website
  * [+] A fair amount of work needs to be done to get the tutorialization up and running since it is its own feature.
## Decision Outcome

**Chosen option:** Add tutorials  
The add tutorials option was chosen because we felt that while it may be a bit in your face in terms of user experience, the overhead given to the user to learn the website may pay off in the long term as they would be more dedicated to using our website since, given they stuck through all the tutorials, they would be more familiar and comfortable with our website.

## Consequences
This could possibly be another option given in the trap door options menu to enable or disable the tutorial. Additionally, we would need to keep track of what tutorials were shown so that the user won't need to sit through the same tutorials twice.

