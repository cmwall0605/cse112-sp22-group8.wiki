## Classes

<dl>
<dt><a href="#HeaderComp">HeaderComp</a></dt>
<dd><p>Shows the current date and the current amount of cycles completed.
Gets completed cycle count from local storage, if it exists. Increments and
saves cycle count to local storage after every completed session.</p>
</dd>
<dt><a href="#TaskItem">TaskItem</a></dt>
<dd><p>The component that represents an individual task. Houses the task&#39;s
information and contains event listeners for play, edit,  delete, and
complete, which it gets from the task list.</p>
</dd>
<dt><a href="#TaskList">TaskList</a></dt>
<dd><p>The component which acts as the manager for tasks. It has the ability to
create tasks, change ordering of tasks in the list, and houses functionality
to play, edit, delete, and complete tasks, which the task item references in
their event listeners. Keeps track of task items and stores/loads their info
for local storage. Additionally, keeps track of the task item to be played
and stores it into local storage for the timer.</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#statsList">statsList</a></dt>
<dd><p>variable holds the List of Statistic for the last 30 days.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#handleLoad">handleLoad()</a></dt>
<dd><p>Called when the page loads. Set up the short break and long break system.
If the retrieved stats don&#39;t exist, then create the stats list as an empty
array. Else, set it up as the stats from storage and determine the session
date.</p>
</dd>
<dt><a href="#handleUnload">handleUnload()</a></dt>
<dd><p>Called before the page unloads (changes, exits, etc.), it determines the
session date and sets up the last visit time for the next instance.</p>
</dd>
<dt><a href="#determineSessionDate">determineSessionDate()</a></dt>
<dd><p>To determine the current date when the user accessing to the index.html.
Calculate the difference of days since the last visit. If it is not the same
work day, create the new object with the current number in counters and add
to the list. Reset the counters current work day.</p>
</dd>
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

<a name="HeaderComp"></a>

## HeaderComp
Shows the current date and the current amount of cycles completed.
Gets completed cycle count from local storage, if it exists. Increments and
saves cycle count to local storage after every completed session.

**Kind**: global class  

* [HeaderComp](#HeaderComp)
    * [new HeaderComp()](#new_HeaderComp_new)
    * [.completedCycles](#HeaderComp+completedCycles)
    * [.completedCycles](#HeaderComp+completedCycles)
    * [.isNewCycle](#HeaderComp+isNewCycle)
    * [.isNewCycle](#HeaderComp+isNewCycle)
    * [.page](#HeaderComp+page)
    * [.page](#HeaderComp+page)
    * [.connectedCallback()](#HeaderComp+connectedCallback)
    * [.attributeChangedCallback(name, oldValue, newValue)](#HeaderComp+attributeChangedCallback)
    * [.renderCounter()](#HeaderComp+renderCounter)
    * [.renderCompletedCount()](#HeaderComp+renderCompletedCount)
    * [.renderSettings()](#HeaderComp+renderSettings)

<a name="new_HeaderComp_new"></a>

### new HeaderComp()
Constructor which attaches a shadow root to this element in open mode

<a name="HeaderComp+completedCycles"></a>

### headerComp.completedCycles
Gets the amount of completed cycles.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+completedCycles"></a>

### headerComp.completedCycles
sets the amount of completed cycles

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+isNewCycle"></a>

### headerComp.isNewCycle
Gets whether it is newcycle.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+isNewCycle"></a>

### headerComp.isNewCycle
Set isnewcycle

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+page"></a>

### headerComp.page
Gets whether it is newcycle.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+page"></a>

### headerComp.page
Set isnewcycle

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+connectedCallback"></a>

### headerComp.connectedCallback()
Called when the header is applied to the DOM; Sets up the header.

**Kind**: instance method of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+attributeChangedCallback"></a>

### headerComp.attributeChangedCallback(name, oldValue, newValue)
Called when an attribute's value is changed. Specifically used to change
The completed cycles and to remove the nav section when the timer starts.

**Kind**: instance method of [<code>HeaderComp</code>](#HeaderComp)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | The name of the attribute being changed |
| oldValue | <code>String</code> | The old value of the given attribute |
| newValue | <code>String</code> | The new value of the given attribute |

<a name="HeaderComp+renderCounter"></a>

### headerComp.renderCounter()
Renders the pomo counter in the header (bottom left).

**Kind**: instance method of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+renderCompletedCount"></a>

### headerComp.renderCompletedCount()
Creates and renders the filled dots using the new cycle and completed
cycles properties.

**Kind**: instance method of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+renderSettings"></a>

### headerComp.renderSettings()
Create and renders the settings pop up page

**Kind**: instance method of [<code>HeaderComp</code>](#HeaderComp)  
<a name="TaskItem"></a>

## TaskItem
The component that represents an individual task. Houses the task's
information and contains event listeners for play, edit,  delete, and
complete, which it gets from the task list.

**Kind**: global class  

* [TaskItem](#TaskItem)
    * [new TaskItem()](#new_TaskItem_new)
    * _instance_
        * [.name](#TaskItem+name)
        * [.current](#TaskItem+current)
        * [.number](#TaskItem+number)
        * [.completed](#TaskItem+completed)
        * [.name](#TaskItem+name)
        * [.current](#TaskItem+current)
        * [.number](#TaskItem+number)
        * [.completed](#TaskItem+completed)
        * [.checkmark](#TaskItem+checkmark)
        * [.taskName](#TaskItem+taskName)
        * [.attributeChangedCallback(name, oldValue, newValue)](#TaskItem+attributeChangedCallback)
        * [.connectedCallback()](#TaskItem+connectedCallback)
        * [.constructShadowDOM()](#TaskItem+constructShadowDOM)
        * [.createCheckmark()](#TaskItem+createCheckmark) ⇒ <code>HTMLSpanElement</code>
        * [.createEditButton()](#TaskItem+createEditButton) ⇒ <code>HTMLButtonElement</code>
        * [.createPlayButton()](#TaskItem+createPlayButton) ⇒
        * [.createProgressBar()](#TaskItem+createProgressBar) ⇒ <code>HTMLDivElement</code>
        * [.createTitle(name)](#TaskItem+createTitle) ⇒ <code>HTMLParagraphElement</code>
        * [.setFunctions(playTask, deleteTask, editTask, setCheck)](#TaskItem+setFunctions)
        * [.updateProgressBar()](#TaskItem+updateProgressBar)
    * _static_
        * [.createDeleteButton()](#TaskItem.createDeleteButton) ⇒ <code>HTMLButtonElement</code>
        * [.createDrag()](#TaskItem.createDrag) ⇒ <code>HTMLSpanElement</code>

<a name="new_TaskItem_new"></a>

### new TaskItem()
Constructor which attaches a shadow root to this element in open mode

<a name="TaskItem+name"></a>

### taskItem.name
Name of the task item given by the user.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+current"></a>

### taskItem.current
The current amount of completed pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+number"></a>

### taskItem.number
The estimated amount of pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+completed"></a>

### taskItem.completed
Wheter or not the task is completed.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+name"></a>

### taskItem.name
Name of the task item given by the user.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+current"></a>

### taskItem.current
The current amount of completed pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+number"></a>

### taskItem.number
The estimated amount of pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+completed"></a>

### taskItem.completed
Wheter or not the task is completed.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+checkmark"></a>

### taskItem.checkmark
the <input> for checkmark from <task-item>

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+taskName"></a>

### taskItem.taskName
the <p>'s content from <task-item>

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+attributeChangedCallback"></a>

### taskItem.attributeChangedCallback(name, oldValue, newValue)
Change one of the attributes of the task. The following are valid
attributes: {string}'name', {number}'number', {string}'completed',
            {number}'current'

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the attribute being changed |
| oldValue | <code>\*</code> | Value is not used, only exists to fit function template |
| newValue | <code>string</code> \| <code>number</code> | new value of the attribute |

<a name="TaskItem+connectedCallback"></a>

### taskItem.connectedCallback()
Invoked each time the task-item is appended into a document-connected
element, usually the task-list; creates all of the items of the task in the
task's shadow DOM.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+constructShadowDOM"></a>

### taskItem.constructShadowDOM()
Constructs the shadow DOM of the task item. Should only be called once
during the initial connected callback.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+createCheckmark"></a>

### taskItem.createCheckmark() ⇒ <code>HTMLSpanElement</code>
Method for creating checkbox icon for the task-item. The checkmark element
shows if the task is completed; user can check/uncheck it, which triggers a
completion event.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLSpanElement</code> - The checkmark element inside the task.  
<a name="TaskItem+createEditButton"></a>

### taskItem.createEditButton() ⇒ <code>HTMLButtonElement</code>
Method for creating edit button for the task-item. The edit button element
handles user interaction and triggers an edit event on click.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLButtonElement</code> - The edit button on the task-item  
<a name="TaskItem+createPlayButton"></a>

### taskItem.createPlayButton() ⇒
Method for creating the play-button. The play button element handles user
interaction and triggers a play event on click.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: the button element with the play-icon  
<a name="TaskItem+createProgressBar"></a>

### taskItem.createProgressBar() ⇒ <code>HTMLDivElement</code>
Method for creating progress bar for the task-item. The progress bar
element shows the progress of the current task; changes based on the
current and number attributes.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLDivElement</code> - The progress bar element.  
<a name="TaskItem+createTitle"></a>

### taskItem.createTitle(name) ⇒ <code>HTMLParagraphElement</code>
Method for creating the task name element. The task name element shows the
name of the task; changes based on name attribute.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLParagraphElement</code> - The elemet containing the task's name.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the task. |

<a name="TaskItem+setFunctions"></a>

### taskItem.setFunctions(playTask, deleteTask, editTask, setCheck)
Sets all of the functions of this task item associated with systems outside
of the task object (modals, allTasks array in task list)

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  

| Param | Type | Description |
| --- | --- | --- |
| playTask | <code>function</code> | function associated with showing the "play" modal. |
| deleteTask | <code>function</code> | function associated with showing the "delete" modal. |
| editTask | <code>function</code> | function associated with showing the "edit" modal. |
| setCheck | <code>function</code> | function associated with completeing the task. |

<a name="TaskItem+updateProgressBar"></a>

### taskItem.updateProgressBar()
Method for updating the progress bar for the task-item. The progress bar
element shows the progress of the current task; changes based on the
current and number attributes.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem.createDeleteButton"></a>

### TaskItem.createDeleteButton() ⇒ <code>HTMLButtonElement</code>
Method for creating delete button for the task-item. The delete button
element handles user interaction and triggers a delete event on click.

**Kind**: static method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLButtonElement</code> - The delete button show on the task-item  
<a name="TaskItem.createDrag"></a>

### TaskItem.createDrag() ⇒ <code>HTMLSpanElement</code>
Method for creating drag icon for the task-item. The drag icon element acts
as a visual indicator that the task can be dragged.

**Kind**: static method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLSpanElement</code> - The drag element of the task  
<a name="TaskList"></a>

## TaskList
The component which acts as the manager for tasks. It has the ability to
create tasks, change ordering of tasks in the list, and houses functionality
to play, edit, delete, and complete tasks, which the task item references in
their event listeners. Keeps track of task items and stores/loads their info
for local storage. Additionally, keeps track of the task item to be played
and stores it into local storage for the timer.

**Kind**: global class  

* [TaskList](#TaskList)
    * [new TaskList()](#new_TaskList_new)
    * _instance_
        * [.addTask(event)](#TaskList+addTask)
        * [.connectedCallback()](#TaskList+connectedCallback)
        * [.deleteTask(event)](#TaskList+deleteTask)
        * [.editTask(event)](#TaskList+editTask)
        * [.establishNodePositions()](#TaskList+establishNodePositions)
        * [.handleDragOver(event)](#TaskList+handleDragOver)
        * [.handleDragStart(event)](#TaskList+handleDragStart)
        * [.renderTask(taskInfo)](#TaskList+renderTask)
        * [.setCheck(event)](#TaskList+setCheck)
        * [.setNodePos(currentYPos)](#TaskList+setNodePos) ⇒ <code>number</code>
    * _static_
        * [.playTask(event)](#TaskList.playTask)

<a name="new_TaskList_new"></a>

### new TaskList()
Constructor which attaches a shadow root to this element in open mode.
Additionally, initializes properties of the TaskList and sets up the inner
HTML (styling)

<a name="TaskList+addTask"></a>

### taskList.addTask(event)
Function which is triggered by the event of the user submitting a new task
from add task modal; Creates a new task item, adds it to the list, and
saves its properties to All tasks array.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Event which triggered this function. |

<a name="TaskList+connectedCallback"></a>

### taskList.connectedCallback()
Invoked each time the task-list is appeneded into a document-connected
element; sets up the list and reads localstorage to set up saved
task-items.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  
<a name="TaskList+deleteTask"></a>

### taskList.deleteTask(event)
Function which is triggered by a delete button event in a task item;
displays the delete modal and then creates an event listener on the delete
modal which, on submission, deletes the task item from the list element and
all tasks array.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | the event which triggered this function; it's target                      should be the button of the task to be deleted. |

<a name="TaskList+editTask"></a>

### taskList.editTask(event)
A function which is triggered by an edit button event in a task item;
displays the event modal and then creates an event listener on the edit
modal which, on submission, edits an existing task and saves its changes to
allTasks.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | the event which triggered this function; it's target                      should be the button of the task to be edited. |

<a name="TaskList+establishNodePositions"></a>

### taskList.establishNodePositions()
For measuring the selected node position from the list.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  
<a name="TaskList+handleDragOver"></a>

### taskList.handleDragOver(event)
While the task is being activly dragged, this function is called;
Notes the current position and swaps with another task when the client
moves the task over a certain threshhold.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | Event which triggers the dragging. Used to get the                      client's current y position. |

<a name="TaskList+handleDragStart"></a>

### taskList.handleDragStart(event)
When a task is first dragged, this function is called with the given event.
Will set the current task node being dragged for future reference as well
as if it was checked.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | The event which triggered the task to be dragged;                      it's targer should be the task-item that is going                      to be dragged. |

<a name="TaskList+renderTask"></a>

### taskList.renderTask(taskInfo)
Set up and render a task-item element and then append it to the task-list.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| taskInfo | <code>Object</code> | Info about the task being created. |
| taskInfo.id | <code>string</code> | Randomly generated id of the pomo. |
| taskInfo.name | <code>string</code> | Name of the task. |
| taskInfo.current | <code>string</code> | Current number of completed pomo tasks. |
| taskInfo.number | <code>string</code> | Estimated number of pomos for the task. |
| taskInfo.completed | <code>string</code> | If the pomo completed. |

<a name="TaskList+setCheck"></a>

### taskList.setCheck(event)
A function which is triggered by an event in task item; on call, it inverts
the task item's completed property and changes the property of that task in
allTasks.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | the event which triggered this function; it's target                      should be the checkmark of the task being set. |

<a name="TaskList+setNodePos"></a>

### taskList.setNodePos(currentYPos) ⇒ <code>number</code>
For deciding which position the selected element goes to as measuring which
is the closest parent and closet children
this function will call establishNodePositions() for selected node position.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  
**Returns**: <code>number</code> - the node position which is associated with the given y
                  position.  

| Param | Type | Description |
| --- | --- | --- |
| currentYPos | <code>number</code> | the y-axis value of the current click on window |

<a name="TaskList.playTask"></a>

### TaskList.playTask(event)
A function which is triggered by a play button event in a task item; on
call, it opens the play modal and sets the current task

**Kind**: static method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>Event</code> | the event which triggered this function; it's target                      should be the button of the task to be played. |

<a name="statsList"></a>

## statsList
variable holds the List of Statistic for the last 30 days.

**Kind**: global variable  
<a name="handleLoad"></a>

## handleLoad()
Called when the page loads. Set up the short break and long break system.
If the retrieved stats don't exist, then create the stats list as an empty
array. Else, set it up as the stats from storage and determine the session
date.

**Kind**: global function  
<a name="handleUnload"></a>

## handleUnload()
Called before the page unloads (changes, exits, etc.), it determines the
session date and sets up the last visit time for the next instance.

**Kind**: global function  
<a name="determineSessionDate"></a>

## determineSessionDate()
To determine the current date when the user accessing to the index.html.
Calculate the difference of days since the last visit. If it is not the same
work day, create the new object with the current number in counters and add
to the list. Reset the counters current work day.

**Kind**: global function  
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
