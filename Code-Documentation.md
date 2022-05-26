## Members

<dl>
<dt><a href="#statsList">statsList</a></dt>
<dd><p>variable holds the List of Statistic for the last 30 days.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#openInfoModal">openInfoModal()</a></dt>
<dd><p>Change the display of the info-modal modal to open</p>
</dd>
<dt><a href="#closeInfoModal">closeInfoModal()</a></dt>
<dd><p>Change the display of the info-modal modal to close</p>
</dd>
<dt><a href="#resetStats">resetStats()</a></dt>
<dd><p>Function when the &#39;reset&#39; button is clicked.
 It will set statsList to be empty list, and reset all the counters.</p>
</dd>
<dt><a href="#loadHandler">loadHandler()</a></dt>
<dd><p>Function is called on window load. Calculates and displays statistics.</p>
</dd>
<dt><a href="#eventCloseStatsModal">eventCloseStatsModal()</a></dt>
<dd><p>Close stats modal if click outside</p>
</dd>
<dt><a href="#unloadHandler">unloadHandler()</a></dt>
<dd><p>Closing or leaving the page will add the modified statsList into localStorage</p>
</dd>
<dt><a href="#openModal">openModal()</a></dt>
<dd><p>Function which sets the modal&#39;s display to be block</p>
</dd>
<dt><a href="#openInfoModal">openInfoModal()</a></dt>
<dd><p>Function which sets the openInfoModal&#39;s display to be block</p>
</dd>
<dt><a href="#closeModal">closeModal()</a></dt>
<dd><p>Close the Modal with X button or cancel button</p>
</dd>
<dt><a href="#eventCloseModal">eventCloseModal(event:)</a></dt>
<dd><p>Close the modal via event</p>
</dd>
<dt><a href="#handleLoad">handleLoad()</a></dt>
<dd><p>Called on window load, finds elements in the browser DOM to attach to the
element variables, and attaches event listeners to them which, based on
their usage, will open or close the modal.</p>
</dd>
<dt><a href="#handleUnload">handleUnload()</a></dt>
<dd><p>Closing or leaving page will remove the TaskList object,
trigger determineSessionDate(), and log the currentDate time</p>
</dd>
<dt><a href="#timerPageInit">timerPageInit()</a></dt>
<dd><p>Initialize the timer page. Render required HTML elements.</p>
</dd>
<dt><a href="#timerLengthInit">timerLengthInit()</a></dt>
<dd><p>Initialize the timer&#39;s length. Initialize them to default value if not previously set.</p>
</dd>
<dt><a href="#taskSelectInit">taskSelectInit()</a></dt>
<dd><p>Used to initialize the task selection dropdown in the create-task form.
Fills the dropdown with the different tasks from the tasks page.</p>
</dd>
<dt><a href="#updateTimerLength">updateTimerLength(lengthType)</a></dt>
<dd><p>Currently, the HTML element&#39;s ID should be the same as the name for the local storage.</p>
</dd>
<dt><a href="#setProgress">setProgress(percent)</a></dt>
<dd><p>Change the style of current timer circle.</p>
</dd>
<dt><a href="#resetProgressRing">resetProgressRing()</a></dt>
<dd><p>Reset progress ring percentage to 0</p>
</dd>
<dt><a href="#hideButtons">hideButtons()</a></dt>
<dd><p>Hide all the different button elements below the timer</p>
</dd>
<dt><a href="#displayBreakComplete">displayBreakComplete()</a></dt>
<dd><p>Display break complete modal, and sound.</p>
</dd>
<dt><a href="#autoContinue">autoContinue()</a></dt>
<dd><p>Automatically continue to next phase</p>
</dd>
<dt><a href="#continueTask">continueTask()</a></dt>
<dd><p>Continue on current task, start another pomo.</p>
</dd>
<dt><a href="#changeTask">changeTask()</a></dt>
<dd><p>Change the current task, go back to task page.</p>
</dd>
<dt><a href="#displayBreak">displayBreak()</a></dt>
<dd><p>Display break page, play sound and change appearance of website.</p>
</dd>
<dt><a href="#startBreak">startBreak()</a></dt>
<dd><p>Start counter for break.</p>
</dd>
<dt><a href="#deselectTask">deselectTask()</a></dt>
<dd><p>Deselects the current task</p>
</dd>
<dt><a href="#startButton">startButton()</a></dt>
<dd><p>Open the create-task form or start the pomodoro timer
depending on whether a task is already selected</p>
</dd>
<dt><a href="#dontShow">dontShow()</a></dt>
<dd><p>Toggles the task creation menu based on the checkmark.
This is done via the localStorage variable disable-create-menu.</p>
</dd>
<dt><a href="#chooseTask">chooseTask()</a></dt>
<dd><p>Disables the create a task options if a task was selected.</p>
</dd>
<dt><a href="#startTimer">startTimer()</a></dt>
<dd><p>Start the pomodoro timer for current task.</p>
</dd>
<dt><a href="#start">start(mins, secs)</a></dt>
<dd><p>Set a timer that count down for 60 second.</p>
</dd>
<dt><a href="#secondsTimer">secondsTimer(startTime, totalSeconds)</a></dt>
<dd><p>The helper function used for setInterval() to achieve the dynamic timer functionality.</p>
</dd>
<dt><a href="#renderTimer">renderTimer(minutes, seconds)</a></dt>
<dd><p>Dynamically renders the HTML elements of the running timer.</p>
</dd>
<dt><a href="#finishedTask">finishedTask()</a></dt>
<dd><p>The function to be called when a timer runs out, or in another word when the
task is finished. It should set the related HTML elements properly and stop the timer.</p>
</dd>
<dt><a href="#createTask">createTask()</a></dt>
<dd><p>Used by the create-task form to create a task
Called when the create-task Start button is called</p>
</dd>
<dt><a href="#distractionCount">distractionCount()</a></dt>
<dd><p>Used to increment distraction count.</p>
</dd>
<dt><a href="#displayFailModal">displayFailModal()</a></dt>
<dd><p>Display modal for fail.</p>
</dd>
<dt><a href="#failSession">failSession()</a></dt>
<dd><p>go back to task page because session is failed.</p>
</dd>
<dt><a href="#quitFailModal">quitFailModal()</a></dt>
<dd><p>do not fail current task.</p>
</dd>
</dl>

<a name="statsList"></a>

## statsList
variable holds the List of Statistic for the last 30 days.

**Kind**: global variable  
<a name="openInfoModal"></a>

## openInfoModal()
Change the display of the info-modal modal to open

**Kind**: global function  
<a name="closeInfoModal"></a>

## closeInfoModal()
Change the display of the info-modal modal to close

**Kind**: global function  
<a name="resetStats"></a>

## resetStats()
Function when the 'reset' button is clicked.
 It will set statsList to be empty list, and reset all the counters.

**Kind**: global function  
<a name="loadHandler"></a>

## loadHandler()
Function is called on window load. Calculates and displays statistics.

**Kind**: global function  
<a name="eventCloseStatsModal"></a>

## eventCloseStatsModal()
Close stats modal if click outside

**Kind**: global function  
<a name="unloadHandler"></a>

## unloadHandler()
Closing or leaving the page will add the modified statsList into localStorage

**Kind**: global function  
<a name="openModal"></a>

## openModal()
Function which sets the modal's display to be block

**Kind**: global function  
<a name="openInfoModal"></a>

## openInfoModal()
Function which sets the openInfoModal's display to be block

**Kind**: global function  
<a name="closeModal"></a>

## closeModal()
Close the Modal with X button or cancel button

**Kind**: global function  
<a name="eventCloseModal"></a>

## eventCloseModal(event:)
Close the modal via event

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event: | <code>event</code> | Javascript events |

<a name="handleLoad"></a>

## handleLoad()
Called on window load, finds elements in the browser DOM to attach to the
element variables, and attaches event listeners to them which, based on
their usage, will open or close the modal.

**Kind**: global function  
<a name="handleUnload"></a>

## handleUnload()
Closing or leaving page will remove the TaskList object,
trigger determineSessionDate(), and log the currentDate time

**Kind**: global function  
<a name="timerPageInit"></a>

## timerPageInit()
Initialize the timer page. Render required HTML elements.

**Kind**: global function  
<a name="timerLengthInit"></a>

## timerLengthInit()
Initialize the timer's length. Initialize them to default value if not previously set.

**Kind**: global function  
<a name="taskSelectInit"></a>

## taskSelectInit()
Used to initialize the task selection dropdown in the create-task form.
Fills the dropdown with the different tasks from the tasks page.

**Kind**: global function  
<a name="updateTimerLength"></a>

## updateTimerLength(lengthType)
Currently, the HTML element's ID should be the same as the name for the local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| lengthType | <code>string</code> | the identifier for which timer's length. |

<a name="setProgress"></a>

## setProgress(percent)
Change the style of current timer circle.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| percent | <code>number</code> | percentage of current progress bar. |

<a name="resetProgressRing"></a>

## resetProgressRing()
Reset progress ring percentage to 0

**Kind**: global function  
<a name="hideButtons"></a>

## hideButtons()
Hide all the different button elements below the timer

**Kind**: global function  
<a name="displayBreakComplete"></a>

## displayBreakComplete()
Display break complete modal, and sound.

**Kind**: global function  
<a name="autoContinue"></a>

## autoContinue()
Automatically continue to next phase

**Kind**: global function  
<a name="continueTask"></a>

## continueTask()
Continue on current task, start another pomo.

**Kind**: global function  
<a name="changeTask"></a>

## changeTask()
Change the current task, go back to task page.

**Kind**: global function  
<a name="displayBreak"></a>

## displayBreak()
Display break page, play sound and change appearance of website.

**Kind**: global function  
<a name="startBreak"></a>

## startBreak()
Start counter for break.

**Kind**: global function  
<a name="deselectTask"></a>

## deselectTask()
Deselects the current task

**Kind**: global function  
<a name="startButton"></a>

## startButton()
Open the create-task form or start the pomodoro timer
depending on whether a task is already selected

**Kind**: global function  
<a name="dontShow"></a>

## dontShow()
Toggles the task creation menu based on the checkmark.
This is done via the localStorage variable disable-create-menu.

**Kind**: global function  
<a name="chooseTask"></a>

## chooseTask()
Disables the create a task options if a task was selected.

**Kind**: global function  
<a name="startTimer"></a>

## startTimer()
Start the pomodoro timer for current task.

**Kind**: global function  
<a name="start"></a>

## start(mins, secs)
Set a timer that count down for 60 second.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| mins | <code>integer</code> | minute of timer |
| secs | <code>integer</code> | second of timer |

<a name="secondsTimer"></a>

## secondsTimer(startTime, totalSeconds)
The helper function used for setInterval() to achieve the dynamic timer functionality.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| startTime | <code>number</code> | the start time for the timer |
| totalSeconds | <code>number</code> | the totally needed seconds for the timer to run |

<a name="renderTimer"></a>

## renderTimer(minutes, seconds)
Dynamically renders the HTML elements of the running timer.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| minutes | <code>number</code> | minutes of the timer |
| seconds | <code>number</code> | seconds of the timer |

<a name="finishedTask"></a>

## finishedTask()
The function to be called when a timer runs out, or in another word when the
task is finished. It should set the related HTML elements properly and stop the timer.

**Kind**: global function  
<a name="createTask"></a>

## createTask()
Used by the create-task form to create a task
Called when the create-task Start button is called

**Kind**: global function  
<a name="distractionCount"></a>

## distractionCount()
Used to increment distraction count.

**Kind**: global function  
<a name="displayFailModal"></a>

## displayFailModal()
Display modal for fail.

**Kind**: global function  
<a name="failSession"></a>

## failSession()
go back to task page because session is failed.

**Kind**: global function  
<a name="quitFailModal"></a>

## quitFailModal()
do not fail current task.

**Kind**: global function  
