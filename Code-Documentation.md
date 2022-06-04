## Classes

<dl>
<dt><a href="#HeaderComp">HeaderComp</a></dt>
<dd><p>&lt;header-comp&gt;</p>
<p>A webcomponent that exists on the top of every page.</p>
<p>Shows the logo and the current amount of pomo cycles completed.
Gets completed cycle count from local storage, if it exists. Increments and
saves cycle count to local storage after every completed session.</p>
</dd>
<dt><a href="#StatsCard">StatsCard</a></dt>
<dd><p>&lt;stats-card&gt;</p>
<p>A webcomponent used to display statistic information on the stats page.</p>
<p>The StatsCard represents a single statistic, and contains an image, a number,
as well as an overall title describing what the stat represents.</p>
</dd>
<dt><a href="#StatsRow">StatsRow</a></dt>
<dd><p>&lt;stats-row&gt;</p>
<p>A webcomponent used to group stat-card components.</p>
<p>The StatsRow represents a the statistics for a single period of time
(1 day, 7 days, 30 days).</p>
</dd>
<dt><a href="#TaskItem">TaskItem</a></dt>
<dd><p>&lt;task-item&gt;</p>
<p>The web component that represents an individual task. Houses the task&#39;s
information and contains event listeners for play, edit,  delete, and
complete, which it gets from the task list.</p>
</dd>
<dt><a href="#TaskList">TaskList</a></dt>
<dd><p>&lt;task-list&gt;</p>
<p>This webcomponent acts as the manager for tasks. It has the ability to
create tasks, change ordering of tasks in the list, and houses functionality
to play, edit, delete, and complete tasks, which the task item references in
their event listeners. Keeps track of task items and stores/loads their info
for local storage. Additionally, keeps track of the task item to be played
and stores it into local storage for the timer.</p>
</dd>
<dt><a href="#TimerButtons">TimerButtons</a></dt>
<dd><p>&lt;timer-buttons&gt;</p>
<p>This webcomponent represents the controls to the timer. It contains all
the buttons and forms that are shown underneath the timer. These controls
allow for starting and stopping the timer, creating new tasks, selecting
preexisting tasks, fail a pomo session, and incrementing the distraction
counter.</p>
<p>This webcomponent also contains the modals for failing a task and for
when a break is complete.</p>
</dd>
<dt><a href="#TimerComp">TimerComp</a></dt>
<dd><p>&lt;timer-comp&gt;</p>
<p>This webcomponent controls the physical display of the timer. It increments
the appearance of the timer based on how much time remains, and also controls
whether the timer is visibily counting down or not.</p>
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
<dt><a href="#resetStats">resetStats()</a></dt>
<dd><p>Function when the &#39;reset&#39; button is clicked.
 It will set statsList to be empty list, and reset all the counters.</p>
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
<dt><a href="#timerOnLoad">timerOnLoad()</a></dt>
<dd><p>Initialize the timer page. Render required HTML elements.</p>
</dd>
<dt><a href="#getTask">getTask()</a> ⇒ <code><a href="#Task">Task</a></code></dt>
<dd><p>Gets the current task using the currentTaskIndex.</p>
</dd>
<dt><a href="#getTasks">getTasks()</a> ⇒ <code><a href="#Task">Array.&lt;Task&gt;</a></code></dt>
<dd><p>Gets the list of all tasks that are saved.</p>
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
<dt><a href="#startBreak">startBreak()</a></dt>
<dd><p>Start counter for break.</p>
</dd>
<dt><a href="#deselectTask">deselectTask()</a></dt>
<dd><p>Deselects the current task</p>
</dd>
<dt><a href="#startTimer">startTimer()</a></dt>
<dd><p>Start the pomodoro timer for current task.</p>
</dd>
<dt><a href="#setTimer">setTimer(minutes, seconds)</a></dt>
<dd><p>Sets the data-minutes-left and data-seconds-left attributes of the
timer-comp based on the passed parameters.</p>
</dd>
<dt><a href="#timerCompCallback">timerCompCallback(mutations)</a></dt>
<dd><p>Called by the MutationObserver set up by timerOnLoad.
Makes changes based on if attributes of the timer-comp are changed.</p>
</dd>
<dt><a href="#finishedTask">finishedTask()</a></dt>
<dd><p>The function to be called when a timer runs out, or in another word when the
task is finished. It should set the related HTML elements properly and stop the timer.</p>
</dd>
<dt><a href="#createTask">createTask()</a></dt>
<dd><p>Used by the create-task form to create a task
Called when the create-task Start button is called</p>
</dd>
<dt><a href="#failSession">failSession()</a></dt>
<dd><p>go back to task page because session is failed.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#StatContent">StatContent</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#StatValues">StatValues</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Task">Task</a> : <code>object</code></dt>
<dd></dd>
</dl>

<a name="HeaderComp"></a>

## HeaderComp
\<header-comp\>

A webcomponent that exists on the top of every page.

Shows the logo and the current amount of pomo cycles completed.
Gets completed cycle count from local storage, if it exists. Increments and
saves cycle count to local storage after every completed session.

**Kind**: global class  

* [HeaderComp](#HeaderComp)
    * [new HeaderComp()](#new_HeaderComp_new)
    * _instance_
        * [.completedCycles](#HeaderComp+completedCycles) : <code>string</code>
        * [.completedCycles](#HeaderComp+completedCycles) : <code>string</code> \| <code>number</code>
        * [.isNewCycle](#HeaderComp+isNewCycle) : <code>string</code>
        * [.isNewCycle](#HeaderComp+isNewCycle) : <code>string</code> \| <code>boolean</code>
        * [.page](#HeaderComp+page) : <code>string</code>
        * [.page](#HeaderComp+page) : <code>&#x27;tasks&#x27;</code> \| <code>&#x27;timer&#x27;</code> \| <code>&#x27;stats&#x27;</code>
        * [.connectedCallback()](#HeaderComp+connectedCallback)
        * [.attributeChangedCallback(name, oldValue, newValue)](#HeaderComp+attributeChangedCallback)
        * [.renderCounter()](#HeaderComp+renderCounter)
        * [.renderCompletedCount()](#HeaderComp+renderCompletedCount)
        * [.renderSettings()](#HeaderComp+renderSettings)
    * _static_
        * [.observedAttributes](#HeaderComp.observedAttributes) : <code>Array.&lt;string&gt;</code>
        * [.determineSessionDate()](#HeaderComp.determineSessionDate)

<a name="new_HeaderComp_new"></a>

### new HeaderComp()
Constructor which attaches a shadow root to this element in open mode.

<a name="HeaderComp+completedCycles"></a>

### headerComp.completedCycles : <code>string</code>
Gets the amount of completed cycles.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+completedCycles"></a>

### headerComp.completedCycles : <code>string</code> \| <code>number</code>
Sets the amount of completed cycles.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+isNewCycle"></a>

### headerComp.isNewCycle : <code>string</code>
Gets whether it is newcycle.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+isNewCycle"></a>

### headerComp.isNewCycle : <code>string</code> \| <code>boolean</code>
Set isnewcycle.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+page"></a>

### headerComp.page : <code>string</code>
Gets what page this header component is on.

**Kind**: instance property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp+page"></a>

### headerComp.page : <code>&#x27;tasks&#x27;</code> \| <code>&#x27;timer&#x27;</code> \| <code>&#x27;stats&#x27;</code>
Sets what page this header component is on.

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
<a name="HeaderComp.observedAttributes"></a>

### HeaderComp.observedAttributes : <code>Array.&lt;string&gt;</code>
Returns a list of the attributes this component interacts with.

**Kind**: static property of [<code>HeaderComp</code>](#HeaderComp)  
<a name="HeaderComp.determineSessionDate"></a>

### HeaderComp.determineSessionDate()
To determine the current date when the user accessing to the index.html.
Calculate the difference of days since the last visit. If it is not the same
work day, create the new object with the current number in counters and add
to the list. Reset the counters current work day.

Called by the connectedCallback function when the header component is rendered onto the page.

**Kind**: static method of [<code>HeaderComp</code>](#HeaderComp)  
<a name="StatsCard"></a>

## StatsCard
\<stats-card\>

A webcomponent used to display statistic information on the stats page.

The StatsCard represents a single statistic, and contains an image, a number,
as well as an overall title describing what the stat represents.

**Kind**: global class  

* [StatsCard](#StatsCard)
    * [new StatsCard()](#new_StatsCard_new)
    * [.connectedCallback()](#StatsCard+connectedCallback)
    * [.getContent()](#StatsCard+getContent) ⇒ [<code>StatContent</code>](#StatContent)
    * [.calculateStat()](#StatsCard+calculateStat) ⇒ [<code>StatValues</code>](#StatValues)
    * [.reset()](#StatsCard+reset)

<a name="new_StatsCard_new"></a>

### new StatsCard()
Attaches a shadow DOM to the webcomponent, as well as adds the link to the
stylesheet.

<a name="StatsCard+connectedCallback"></a>

### statsCard.connectedCallback()
Called when the webcomponent is applied to the DOM; Sets up the webcomponent.

**Kind**: instance method of [<code>StatsCard</code>](#StatsCard)  
<a name="StatsCard+getContent"></a>

### statsCard.getContent() ⇒ [<code>StatContent</code>](#StatContent)
Gets what the contents of this card should be based off of its attributes.

**Kind**: instance method of [<code>StatsCard</code>](#StatsCard)  
<a name="StatsCard+calculateStat"></a>

### statsCard.calculateStat() ⇒ [<code>StatValues</code>](#StatValues)
Goes through the statsList in localStorage and calculates all the
relevant data for the stats being tracked in the given time period.

The time period is established via the stat-length attribute.

**Kind**: instance method of [<code>StatsCard</code>](#StatsCard)  
<a name="StatsCard+reset"></a>

### statsCard.reset()
Recalculates the stat value for this card.

Called by the stats-page after the Reset stats button is pressed.

**Kind**: instance method of [<code>StatsCard</code>](#StatsCard)  
<a name="StatsRow"></a>

## StatsRow
\<stats-row\>

A webcomponent used to group stat-card components.

The StatsRow represents a the statistics for a single period of time
(1 day, 7 days, 30 days).

**Kind**: global class  

* [StatsRow](#StatsRow)
    * [new StatsRow()](#new_StatsRow_new)
    * [.connectedCallback()](#StatsRow+connectedCallback)

<a name="new_StatsRow_new"></a>

### new StatsRow()
Attaches a shadow DOM to the webcomponent, as well as adds the link to the
stylesheet.

<a name="StatsRow+connectedCallback"></a>

### statsRow.connectedCallback()
Called when the webcomponent is applied to the DOM; Sets up the webcomponent.

**Kind**: instance method of [<code>StatsRow</code>](#StatsRow)  
<a name="TaskItem"></a>

## TaskItem
\<task-item\>

The web component that represents an individual task. Houses the task's
information and contains event listeners for play, edit,  delete, and
complete, which it gets from the task list.

**Kind**: global class  

* [TaskItem](#TaskItem)
    * [new TaskItem()](#new_TaskItem_new)
    * _instance_
        * [.name](#TaskItem+name) : <code>string</code>
        * [.name](#TaskItem+name) : <code>string</code>
        * [.current](#TaskItem+current) : <code>string</code> \| <code>number</code>
        * [.current](#TaskItem+current) : <code>string</code>
        * [.number](#TaskItem+number) : <code>string</code> \| <code>number</code>
        * [.number](#TaskItem+number) : <code>string</code>
        * [.completed](#TaskItem+completed) : <code>string</code> \| <code>boolean</code>
        * [.completed](#TaskItem+completed) : <code>string</code>
        * [.checkmark](#TaskItem+checkmark) : <code>HTMLInputElement</code>
        * [.taskName](#TaskItem+taskName) : <code>string</code>
        * [.attributeChangedCallback(name, _, newValue)](#TaskItem+attributeChangedCallback)
        * [.connectedCallback()](#TaskItem+connectedCallback)
        * [.constructShadowDOM()](#TaskItem+constructShadowDOM)
        * [.createCheckmark()](#TaskItem+createCheckmark) ⇒ <code>HTMLInputElement</code>
        * [.createEditButton()](#TaskItem+createEditButton) ⇒ <code>HTMLButtonElement</code>
        * [.createPlayButton()](#TaskItem+createPlayButton) ⇒ <code>HTMLButtonElement</code>
        * [.createProgressBar()](#TaskItem+createProgressBar) ⇒ <code>HTMLElement</code>
        * [.createTitle(name)](#TaskItem+createTitle) ⇒ <code>HTMLHeadingElement</code>
        * [.setFunctions(playTask, deleteTask, editTask, setCheck)](#TaskItem+setFunctions)
        * [.setUpEdit()](#TaskItem+setUpEdit)
        * [.updateProgressBar()](#TaskItem+updateProgressBar)
    * _static_
        * [.observedAttributes](#TaskItem.observedAttributes) : <code>Array.&lt;string&gt;</code>
        * [.createDeleteButton()](#TaskItem.createDeleteButton) ⇒ <code>HTMLButtonElement</code>
        * [.createDrag()](#TaskItem.createDrag) ⇒ <code>HTMLElement</code>

<a name="new_TaskItem_new"></a>

### new TaskItem()
Constructor which attaches a shadow root to this element in open mode.

<a name="TaskItem+name"></a>

### taskItem.name : <code>string</code>
Sets the name of the task item given by the user.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+name"></a>

### taskItem.name : <code>string</code>
Gets the name of the task item given by the user.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+current"></a>

### taskItem.current : <code>string</code> \| <code>number</code>
Sets the current amount of completed pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+current"></a>

### taskItem.current : <code>string</code>
Gets the current amount of completed pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+number"></a>

### taskItem.number : <code>string</code> \| <code>number</code>
Sets the estimated amount of pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+number"></a>

### taskItem.number : <code>string</code>
Gets the estimated amount of pomos on the task.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+completed"></a>

### taskItem.completed : <code>string</code> \| <code>boolean</code>
Sets whether or not the task is completed.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+completed"></a>

### taskItem.completed : <code>string</code>
Gets whether or not the task is completed.

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+checkmark"></a>

### taskItem.checkmark : <code>HTMLInputElement</code>
Gets the input-element (the checkmark) from this task-item

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+taskName"></a>

### taskItem.taskName : <code>string</code>
Gets the p-element's content from this task-item

**Kind**: instance property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+attributeChangedCallback"></a>

### taskItem.attributeChangedCallback(name, _, newValue)
Change one of the attributes of the task. The following are valid
attributes: {string}'name', {number}'number', {string}'completed',
            {number}'current'

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the attribute being changed |
| _ | <code>\*</code> | Value is not used, only exists to fit function template |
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

### taskItem.createCheckmark() ⇒ <code>HTMLInputElement</code>
Method for creating checkbox icon for the task-item. The checkmark element
shows if the task is completed; user can check/uncheck it, which triggers a
completion event.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLInputElement</code> - The checkmark element inside the task.  
<a name="TaskItem+createEditButton"></a>

### taskItem.createEditButton() ⇒ <code>HTMLButtonElement</code>
Method for creating edit button for the task-item. The edit button element
handles user interaction and triggers an edit event on click.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLButtonElement</code> - The edit button on the task-item  
<a name="TaskItem+createPlayButton"></a>

### taskItem.createPlayButton() ⇒ <code>HTMLButtonElement</code>
Method for creating the play-button. The play button element handles user
interaction and triggers a play event on click.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLButtonElement</code> - The button element with the play-icon  
<a name="TaskItem+createProgressBar"></a>

### taskItem.createProgressBar() ⇒ <code>HTMLElement</code>
Method for creating progress bar for the task-item. The progress bar
element shows the progress of the current task; changes based on the
current and number attributes.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLElement</code> - The progress bar element.  
<a name="TaskItem+createTitle"></a>

### taskItem.createTitle(name) ⇒ <code>HTMLHeadingElement</code>
Method for creating the task name element. The task name element shows the
name of the task; changes based on name attribute.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLHeadingElement</code> - The elemet containing the task's name.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the task. |

<a name="TaskItem+setFunctions"></a>

### taskItem.setFunctions(playTask, deleteTask, editTask, setCheck)
Sets the functions called by this element when different buttons are pressed.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  

| Param | Type | Description |
| --- | --- | --- |
| playTask | <code>function</code> | function associated with the "play" button. |
| deleteTask | <code>function</code> | function associated with the "delete" button. |
| editTask | <code>function</code> | function associated with the "edit" button. |
| setCheck | <code>function</code> | function associated with the checkmark button. |

<a name="TaskItem+setUpEdit"></a>

### taskItem.setUpEdit()
This function handles opening and closing the edit form via the permit attribute
of the form element. The CSS will choose the height of the form element based off
of the permit attribute (0 when false, based on screen size when true).

This function will also make the task-item undraggable while being edited.

Calling this function will toggle the permit attribute.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem+updateProgressBar"></a>

### taskItem.updateProgressBar()
Method for updating the progress bar for the task-item. The progress bar
element shows the progress of the current task; changes based on the
current and number attributes.

**Kind**: instance method of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem.observedAttributes"></a>

### TaskItem.observedAttributes : <code>Array.&lt;string&gt;</code>
Returns a list of the attributes this component interacts with.

**Kind**: static property of [<code>TaskItem</code>](#TaskItem)  
<a name="TaskItem.createDeleteButton"></a>

### TaskItem.createDeleteButton() ⇒ <code>HTMLButtonElement</code>
Method for creating delete button for the task-item. The delete button
element handles user interaction and triggers a delete event on click.

**Kind**: static method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLButtonElement</code> - The delete button show on the task-item  
<a name="TaskItem.createDrag"></a>

### TaskItem.createDrag() ⇒ <code>HTMLElement</code>
Method for creating drag icon for the task-item. The drag icon element acts
as a visual indicator that the task can be dragged.

**Kind**: static method of [<code>TaskItem</code>](#TaskItem)  
**Returns**: <code>HTMLElement</code> - The drag element of the task  
<a name="TaskList"></a>

## TaskList
\<task-list\>

This webcomponent acts as the manager for tasks. It has the ability to
create tasks, change ordering of tasks in the list, and houses functionality
to play, edit, delete, and complete tasks, which the task item references in
their event listeners. Keeps track of task items and stores/loads their info
for local storage. Additionally, keeps track of the task item to be played
and stores it into local storage for the timer.

**Kind**: global class  

* [TaskList](#TaskList)
    * [new TaskList()](#new_TaskList_new)
    * _instance_
        * [.addTask(givenId, isCompleted, givenName, totalCount, currentCount, givenNote)](#TaskList+addTask)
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

### taskList.addTask(givenId, isCompleted, givenName, totalCount, currentCount, givenNote)
Function which is triggered by the event of the user submitting a new task
from add task modal; Creates a new task item, adds it to the list, and
saves its properties to the allTasks array in local storage.

**Kind**: instance method of [<code>TaskList</code>](#TaskList)  

| Param | Type | Description |
| --- | --- | --- |
| givenId | <code>string</code> | A unique string identifying the task, generated randomly |
| isCompleted | <code>string</code> \| <code>boolean</code> | Whether the task has been completed |
| givenName | <code>string</code> | The name of the task |
| totalCount | <code>string</code> \| <code>number</code> | The estimated number of pomos needed to complete the task |
| currentCount | <code>string</code> \| <code>number</code> | The current number of pomos spent on the task |
| givenNote | <code>string</code> | A note included with the task |

<a name="TaskList+connectedCallback"></a>

### taskList.connectedCallback()
Invoked each time the task-list is appended into a document-connected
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
For measuring the selected node's position in the list.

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

<a name="TimerButtons"></a>

## TimerButtons
\<timer-buttons\>

This webcomponent represents the controls to the timer. It contains all
the buttons and forms that are shown underneath the timer. These controls
allow for starting and stopping the timer, creating new tasks, selecting
preexisting tasks, fail a pomo session, and incrementing the distraction
counter.

This webcomponent also contains the modals for failing a task and for
when a break is complete.

**Kind**: global class  

* [TimerButtons](#TimerButtons)
    * [new TimerButtons()](#new_TimerButtons_new)
    * _instance_
        * [.connectedCallback()](#TimerButtons+connectedCallback)
        * [.createButtons()](#TimerButtons+createButtons) ⇒ <code>HTMLElement</code>
        * [.buildCreateTaskForm()](#TimerButtons+buildCreateTaskForm) ⇒ <code>HTMLFormElement</code>
        * [.createBreakEndDialog()](#TimerButtons+createBreakEndDialog) ⇒ <code>HTMLDialogElement</code>
        * [.createFailDialog()](#TimerButtons+createFailDialog) ⇒ <code>HTMLDialogElement</code>
        * [.setDisableTaskForm()](#TimerButtons+setDisableTaskForm)
        * [.openFailDialog()](#TimerButtons+openFailDialog)
        * [.openTaskForm()](#TimerButtons+openTaskForm)
        * [.startSession()](#TimerButtons+startSession)
        * [.hideButtons()](#TimerButtons+hideButtons)
        * [.createTaskSelect()](#TimerButtons+createTaskSelect)
        * [.setupBreak()](#TimerButtons+setupBreak)
        * [.displayBreakComplete()](#TimerButtons+displayBreakComplete)
        * [.hideFailDialog()](#TimerButtons+hideFailDialog)
        * [.countDistraction()](#TimerButtons+countDistraction)
        * [.setFunctions(changeTask, continueTask, createTask, failSession, getTask, getTasks, startBreak, startTimer)](#TimerButtons+setFunctions)
    * _static_
        * [.createButton(attributeName, value, content)](#TimerButtons.createButton) ⇒ <code>HTMLButtonElement</code>
        * [.createElementWithAttributes(tagName, attributes, attrValues, content)](#TimerButtons.createElementWithAttributes) ⇒ <code>HTMLElement</code>

<a name="new_TimerButtons_new"></a>

### new TimerButtons()
Creates a shadow DOM and attaches it to this element. Also adds default
functions to this object.

<a name="TimerButtons+connectedCallback"></a>

### timerButtons.connectedCallback()
Invoked each time the timer-buttons is appended into a document-connected
element. Adds all the subelements to this webcomponent.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+createButtons"></a>

### timerButtons.createButtons() ⇒ <code>HTMLElement</code>
Creates the different buttons and forms that exist in this webcomponent.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLElement</code> - A section element containing the buttons and forms  
<a name="TimerButtons+buildCreateTaskForm"></a>

### timerButtons.buildCreateTaskForm() ⇒ <code>HTMLFormElement</code>
Builds the form element which is used to create a new task. This form
contains a select menu for selection of a previously created task,
as well a text field and number field for creating a new task. Finally,
it contains a checkbox to prevent display of the create-task form again.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLFormElement</code> - A form element with the relevant subelements  
<a name="TimerButtons+createBreakEndDialog"></a>

### timerButtons.createBreakEndDialog() ⇒ <code>HTMLDialogElement</code>
Creates a dialog element used when a short or long break is completed.
It offers the user the choice to either continue with the current
task or choose a new task to work on.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLDialogElement</code> - The break end modal  
<a name="TimerButtons+createFailDialog"></a>

### timerButtons.createFailDialog() ⇒ <code>HTMLDialogElement</code>
Creates a dialog element used when a user wants to fail a session.
It offers the user the choice to either continue or cancel.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLDialogElement</code> - The fail modal  
<a name="TimerButtons+setDisableTaskForm"></a>

### timerButtons.setDisableTaskForm()
Toggles the task creation menu based on the checkmark.
This is done via the localStorage variable disable-create-menu.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+openFailDialog"></a>

### timerButtons.openFailDialog()
Display modal for fail.

This is called by the fail button.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+openTaskForm"></a>

### timerButtons.openTaskForm()
Open the create-task form or start the pomodoro timer
depending on whether a task is already selected.

Called by the start button.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+startSession"></a>

### timerButtons.startSession()
Starts a pomo session.

Called by openTaskForm.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+hideButtons"></a>

### timerButtons.hideButtons()
Hide all the different button elements below the timer.

Called whenever a new set of buttons is rendered.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+createTaskSelect"></a>

### timerButtons.createTaskSelect()
Used to initialize the task selection dropdown in the create-task form.
Fills the dropdown with the different tasks from the tasks page.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+setupBreak"></a>

### timerButtons.setupBreak()
Display break page, play sound and change appearance of website.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+displayBreakComplete"></a>

### timerButtons.displayBreakComplete()
Display break complete modal, and sound.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+hideFailDialog"></a>

### timerButtons.hideFailDialog()
do not fail current task.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+countDistraction"></a>

### timerButtons.countDistraction()
Used to increment distraction count.

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  
<a name="TimerButtons+setFunctions"></a>

### timerButtons.setFunctions(changeTask, continueTask, createTask, failSession, getTask, getTasks, startBreak, startTimer)
Used by timer.js to interact with the timer-buttons component

**Kind**: instance method of [<code>TimerButtons</code>](#TimerButtons)  

| Param | Type |
| --- | --- |
| changeTask | <code>function</code> | 
| continueTask | <code>function</code> | 
| createTask | <code>function</code> | 
| failSession | <code>function</code> | 
| getTask | <code>function</code> | 
| getTasks | <code>function</code> | 
| startBreak | <code>function</code> | 
| startTimer | <code>function</code> | 

<a name="TimerButtons.createButton"></a>

### TimerButtons.createButton(attributeName, value, content) ⇒ <code>HTMLButtonElement</code>
A helper function to simplify button creation.

**Kind**: static method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLButtonElement</code> - A button element with the given attribute and textContent  

| Param | Type | Description |
| --- | --- | --- |
| attributeName | <code>string</code> | The name of an attribute |
| value | <code>string</code> | The value given to the named attribute |
| content | <code>string</code> | The textContent of the button element |

<a name="TimerButtons.createElementWithAttributes"></a>

### TimerButtons.createElementWithAttributes(tagName, attributes, attrValues, content) ⇒ <code>HTMLElement</code>
A helper function to simplify the creation of an element.

**Kind**: static method of [<code>TimerButtons</code>](#TimerButtons)  
**Returns**: <code>HTMLElement</code> - An element with the given attributes and textContent  

| Param | Type | Description |
| --- | --- | --- |
| tagName | <code>string</code> | The tag of the element to be created |
| attributes | <code>Array.&lt;string&gt;</code> \| <code>string</code> | Either a list of attribute names, or a single attribute |
| attrValues | <code>Array.&lt;string&gt;</code> \| <code>string</code> | Either a list of attribute values, or a single value |
| content | <code>string</code> | The textContent of the element |

<a name="TimerComp"></a>

## TimerComp
\<timer-comp\>

This webcomponent controls the physical display of the timer. It increments
the appearance of the timer based on how much time remains, and also controls
whether the timer is visibily counting down or not.

**Kind**: global class  

* [TimerComp](#TimerComp)
    * [new TimerComp()](#new_TimerComp_new)
    * _instance_
        * [.dataMinutesLeft](#TimerComp+dataMinutesLeft) : <code>string</code> \| <code>number</code>
        * [.dataMinutesLeft](#TimerComp+dataMinutesLeft) : <code>string</code>
        * [.dataSecondsLeft](#TimerComp+dataSecondsLeft) : <code>string</code> \| <code>number</code>
        * [.dataSecondsLeft](#TimerComp+dataSecondsLeft) : <code>string</code>
        * [.dataRunning](#TimerComp+dataRunning) : <code>string</code> \| <code>boolean</code>
        * [.dataRunning](#TimerComp+dataRunning) : <code>string</code>
        * [.attributeChangedCallback(name, _, newValue)](#TimerComp+attributeChangedCallback)
        * [.connectedCallback()](#TimerComp+connectedCallback)
        * [.resetProgressRing()](#TimerComp+resetProgressRing)
        * [.setProgress(percent)](#TimerComp+setProgress)
        * [.start()](#TimerComp+start)
        * [.secondsTimer(startTime, totalSeconds)](#TimerComp+secondsTimer)
        * [.stopTimer()](#TimerComp+stopTimer)
    * _static_
        * [.observedAttributes](#TimerComp.observedAttributes) : <code>Array.&lt;string&gt;</code>

<a name="new_TimerComp_new"></a>

### new TimerComp()
Constructor which attaches a shadow root to this element in open mode

<a name="TimerComp+dataMinutesLeft"></a>

### timerComp.dataMinutesLeft : <code>string</code> \| <code>number</code>
Sets the number of minutes remaining on timer

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+dataMinutesLeft"></a>

### timerComp.dataMinutesLeft : <code>string</code>
Gets the number of minutes remaining on timer

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+dataSecondsLeft"></a>

### timerComp.dataSecondsLeft : <code>string</code> \| <code>number</code>
Sets the number of seconds remaining on timer

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+dataSecondsLeft"></a>

### timerComp.dataSecondsLeft : <code>string</code>
Gets the number of seconds remaining on timer

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+dataRunning"></a>

### timerComp.dataRunning : <code>string</code> \| <code>boolean</code>
Sets whether timer is running

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+dataRunning"></a>

### timerComp.dataRunning : <code>string</code>
Gets whether timer is running

**Kind**: instance property of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+attributeChangedCallback"></a>

### timerComp.attributeChangedCallback(name, _, newValue)
Called when an attribute is changed. Triggers timer to start. Also
changes display of timer when minutesLeft or secondsLeft are changed.

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the attribute being changed |
| _ | <code>\*</code> | Value is not used, only exists to fit function template |
| newValue | <code>string</code> \| <code>number</code> | new value of the attribute |

<a name="TimerComp+connectedCallback"></a>

### timerComp.connectedCallback()
Called when the header is applied to the DOM; Sets up html, links css, and
sets initial timer ring display.

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+resetProgressRing"></a>

### timerComp.resetProgressRing()
Reset progress ring percentage to 0

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+setProgress"></a>

### timerComp.setProgress(percent)
Change the style of current timer circle.

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  

| Param | Type | Description |
| --- | --- | --- |
| percent | <code>number</code> | percentage of current progress bar. |

<a name="TimerComp+start"></a>

### timerComp.start()
Start the timer countdown

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp+secondsTimer"></a>

### timerComp.secondsTimer(startTime, totalSeconds)
The helper function used for setInterval() to achieve the dynamic timer functionality.

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  

| Param | Type | Description |
| --- | --- | --- |
| startTime | <code>number</code> | the start time for the timer |
| totalSeconds | <code>number</code> | the totally needed seconds for the timer to run |

<a name="TimerComp+stopTimer"></a>

### timerComp.stopTimer()
Stops the timer and prevents it from updating further.

Called when the time remaining gets to 0.

**Kind**: instance method of [<code>TimerComp</code>](#TimerComp)  
<a name="TimerComp.observedAttributes"></a>

### TimerComp.observedAttributes : <code>Array.&lt;string&gt;</code>
Returns the attributes of the timer-comp that are monitored

**Kind**: static property of [<code>TimerComp</code>](#TimerComp)  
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
<a name="resetStats"></a>

## resetStats()
Function when the 'reset' button is clicked.
 It will set statsList to be empty list, and reset all the counters.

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
<a name="timerOnLoad"></a>

## timerOnLoad()
Initialize the timer page. Render required HTML elements.

**Kind**: global function  
<a name="getTask"></a>

## getTask() ⇒ [<code>Task</code>](#Task)
Gets the current task using the currentTaskIndex.

**Kind**: global function  
<a name="getTasks"></a>

## getTasks() ⇒ [<code>Array.&lt;Task&gt;</code>](#Task)
Gets the list of all tasks that are saved.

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
<a name="startBreak"></a>

## startBreak()
Start counter for break.

**Kind**: global function  
<a name="deselectTask"></a>

## deselectTask()
Deselects the current task

**Kind**: global function  
<a name="startTimer"></a>

## startTimer()
Start the pomodoro timer for current task.

**Kind**: global function  
<a name="setTimer"></a>

## setTimer(minutes, seconds)
Sets the data-minutes-left and data-seconds-left attributes of the
timer-comp based on the passed parameters.

**Kind**: global function  

| Param | Type |
| --- | --- |
| minutes | <code>string</code> \| <code>number</code> | 
| seconds | <code>string</code> \| <code>number</code> | 

<a name="timerCompCallback"></a>

## timerCompCallback(mutations)
Called by the MutationObserver set up by timerOnLoad.
Makes changes based on if attributes of the timer-comp are changed.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| mutations | <code>Array.&lt;object&gt;</code> | Passed by the MutationObserver |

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
<a name="failSession"></a>

## failSession()
go back to task page because session is failed.

**Kind**: global function  
<a name="StatContent"></a>

## StatContent : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| srcUrl | <code>string</code> | The path to the image used for the card. |
| altText | <code>string</code> | The alt text for the image. |
| imgWidth | <code>string</code> | The width of the image. |
| imgHeight | <code>string</code> | The height of the image. |
| cardTitle | <code>string</code> | The title describing the stat. |
| stat | <code>number</code> \| <code>string</code> | The number showing the value of the stat. |

<a name="StatValues"></a>

## StatValues : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| completedPomos | <code>number</code> | How many pomos have been completed. |
| avgDistractions | <code>string</code> | How many distractions have occurred. |
| successRate | <code>string</code> | A string representation of the percent of pomos completed. |

<a name="Task"></a>

## Task : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| completed | <code>boolean</code> | Whether the task has been marked as completed |
| current | <code>number</code> | How many sessions have been completed for this task |
| id | <code>string</code> | The unique identifier for this task |
| name | <code>string</code> | The name of the task |
| note | <code>string</code> | The note associated with the task |
| number | <code>string</code> | The estimated total number of sessions for this task |

