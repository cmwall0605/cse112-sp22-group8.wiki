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

# 008 - Timer as Home Page
* Date: 05/11/2022
* Status: COMPLETED

## Context and Problem Statement
* **Context:**

Devs and users have found the timer to be initially confusing since it starts on the task list page like a todo list and doesn't immediately appear to be a pomo timer.

## Considered Options
* Leave as is (no work)
* Make timer page new homepage (requires refactoring)

## Decision Outcome

**Chosen option:** 
We decided the timer page should be the new homepage as that makes it more clear what our product is. 

## Consequences
We will have to do more refactoring.

# 009 - Edit Tasks on Timer Page
* Date: 05/11/2022
* Status: COMPLETED

## Context and Problem Statement
* **Context:**

Since we are setting the timer as the homepage, we need to be able to edit tasks from there. 

## Considered Options
* Integrate To-do list into timer page
* Leave pages separate, use modal to select task from Storage system
  * Enforce task selection
  * Don't enforce task selection

[Userflow diagrams and rough wireframes](../design-diagrams/editTasksModalAndTimerPageFlows.pdf)

## Decision Outcome

**Chosen option:** 
We will leave the pages separate and use the modal to select a task. We will try to implement it in a modular manner so that we can decide on enforcing task selection later. 

## Consequences
A GitHub Issue has been made. This task will be a moderate one relative to others. 

# 010 - Dry Website
* Date: 05/22/22
  * (Originally created 05/18/22 on paper and was converted in markdown on 05/22)
* Status: COMPLETED

## Context and Problem Statement
Website is far too dry. Looks like it was made by an AI running on AA batteries.

## Considered Options
* Mascot to spice things up, add personality to an otherwise blah website
  * [+] More fun
  * [-] Might be gaudy
  * [-] Might be distracting
* Refinement of what we have
  * [+] The little things are what matter
  * [-] A lot of effort
## Decision Outcome

**Chosen option:** Both  
We will be going with both options, though more of a focus on the mascot. This
is because the mascot, while potentially gaudy, can add a lot of personality
without much effort (see GitHub). We can still implement improvements to the UI,
but it would be alright if it isn't the most beautiful website on earth. As long
as it looks nice that should be good enough.

## Consequences
We need to design a mascot (or possibly hire someone) and then implement it into
the UI of the website in a non-intrusive way. We also need to improve the UI
through polish.

# 011 - Web Components
* Date: 05/22/22
  * (Originally created 05/18/22 on paper and was converted in markdown on 05/22)
* Status: COMPLETED

## Context and Problem Statement
Right now we are stuck between HTML elements and Web components. This mishmash of
structures in the HTML is rather confusing from a developer perspective.
Additionally, a ton of our static HTML is extremely un-semantic and so it reaps
none of the benefits that could possibly come from doing HTML.

## Considered Options
* Web Components
  * [+] We are a web app so any cons with web components is null and void.
  * [-] Fully committing would take time
* HTML
  * [+] Possibly easier
  * [-] Less in line with the essence of our website.
## Decision Outcome

**Chosen option:** Web Components. This will most likely be more work, but the
effort will be well worth it. For starters, it would give us a ton of
mobility for our components, allowing us to have more ease of use with manipulating the
UI. Additionally, it will provide far more simplicity and organization from a DX
point of view which would help speed up processes that otherwise could have
been bogged down in confusion.


## Consequences
Things that would need to happen is removing a ton of the elements statically
created in the HTML file and migrate their construction into web components.
This is especially true for the timer and stats visualizations, which would
require careful consideration as to how it will be moved.

# 012 - Noob System
* Date: 05/22/22
  * (Originally created 05/21/22 on whiteboard and was converted to markdown on 
    05/22)
* Status: COMPLETED (EDIT: PUSHED TO BACKLOG)

## Context and Problem Statement
We were planning on adding a new-user system. Essentially, now that you can
start the timer without a task, we should be able to tell the user as a
warning that they don't have a task enabled incase they forgot to choose/create
one (and it also allows us to sneak our opinionated approach on the Pomodoro
process onto the user). The user can either choose a created task, create a new
one, or just continue onwards. The user can also have the option of disabling
this option if they are not the type to make tasks. However, we are planning on
having a logic system for "noobs". Essentially, when the user first enter the
page, they will be marked  as a noob. A noob will not receive this pop up and
will be able to run the start task. In other words, a noob will not be prompted
to choose/create a task. However, after every session, the noob will be asked if
they wish to continue or create a task. They can either continue and stay a
noob, or create a task. They will then be redirected to the task page and will
no longer be marked a noob (they can also be unmarked by perusing the top bar
and going to the task page on their own). Once they are no longer a noob, they
will now receive the warning if they don't have a task (and they can also disable it).  
The logic behind this is that there are two big things going on with the
Pomodoro timer: the timer and the task management, both of which have the
purpose of improving time management. The timer is meant to act as a micro time
management where the user learns to stay focused on 25 minute intervals and
adhere to some form of immediate regiment. The the task management is meant to
act as a macro time management, where the user can begin to consider managing
their time on a larger scale, that is they can plan out their day with tasks and
manage not just their immediate time but their entire day. With this in mind, we
must look back to our audience and see that many of the people coming in are
people with poor management skills but are willing to change. If we gave both
tools to the user, they might get easily burned out trying learn how to manage
both their immediate time and their long term time. So we first give them the
ability to manage their "micro", and we don't bring up the idea of tasks to them
so that we don't overload them immediately. The hope is that once they
participate with the timer long enough, they will have a fair handling of the
immediate time management (or at least  a tolerance to it), and they would then
begin to explore into other options. At this point now that they have the micro
down, they can begin to learn the macro, which is the task system. But it hinges
the idea that without learning how to control the micro, how can we expect them
to have a handle on the macro?  
There was some contention on this point because James though this would
undermine our opinionated natured for the user and may frustrate users who would
want tasks immediately, but we decided to go through with implementation with A/B
testing as a compromise (have the noob system enabled for some and disabled for
others to see which types of users have a better retention).  
TL;DR : 1st time visitors won't be asked to set up tasks until they are 
comfortable with the timer system. After they enter the task page, they 
will be unmarked as "noobs" and will be prompted with warnings to have a task 
when starting the timer without one

## Considered Options
* Implement this?
  * [+] This implementation could benefit users because it would  allow for 
    users to ease into the pomodoro timer process. first getting used to working
    on a timer and then getting used to the task list.
  * [-] This possibly would undermine the opinionated nature of our website, 
    allowing for users to skip the Pomodoro process as intended or worse, not 
    even realize that the process exists.
  * [] A bit of extra effort into setting up this logic (though honest it is not
    a whole lot).

## Decision Outcome

**Chosen option:** Implement with a caveat. Will will be implementing this on
the condition that we will do A/B testing and analytics to see if this decision
truly does increase user retention or if adding the warning for everyone is
better.


## Consequences
The logic for determining if the warning should occur needs to be implemented.  
UPDATE: Since analytics was pushed backed, we could not reasonably see A/B as
a means to determining what would be the best route to take for this. As a 
result, we decided to choose the more opinionated option of forcing the
system on initial users. We worried that this might overload the user with
options, but they are given the option to ignore this warning, which means
that if they find it better to start on the micro, they can make that 
decision for themselves.

# 013 - CSS
* Date: 05/22/22
  * (Originally created 05/21/22 in meeting and was converted to markdown on 
    05/22)
* Status: COMPLETED

## Context and Problem Statement
we should have a universal main.css file which houses all the rules which are
shared by all three pages and then throw all the remaining styles into the HTML.
This is so that the user only needs to download the main.css once to get all the
shared info, the html file, the js, and the web components. The big reason is
that instead of each html file having a separate css file which needs to be
downloaded by the user, they only need 1 file (main.css) and any spare rules
will be put the HTML.

## Considered Options
* Implement this?
  * [+] We will have a universal main.css file to maintain consistency
  * [+] CSS files will be a lot of organized, simple and consistent.
  * [-] A fair amount of legwork for a little bit of benefits provided.

## Decision Outcome

**Chosen option:** We will be implementing this because it will provide good
benefits to simplicity and organization of the code base.


## Consequences
We would need to have some focus on determining what rules are universal and
which ones are not. We would need to take the universal rules and put them into
a css file and the rest will be placed in their respective HTML file.

# 014 - Remove Date
* Date: 05/24/22
* Status: COMPLETED

## Context and Problem Statement
A minor design issue is that we felt should be mentioned. Currently the top left
displays the date, but honestly this would never be useful. On the desktop the
date is constantly shown on the bottom right so it is entirely redundant and on
mobile, often the date is shown in the toolbar in the top so it again acts as
redundant info.

## Considered Options
* Remove the Date
  * [+] Less visual clutter.
  * [+] Less redundant data being thrown at the user.

## Decision Outcome

**Chosen option:** Remove the Date


## Consequences
The date should be replaced with something meaningful.

