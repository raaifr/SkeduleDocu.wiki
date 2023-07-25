Todo items are a list of things that user want to get done or that need to get done throughout the day. The application will then remind the users of these items before the end of the day for it to be completed. Todo items will also be displayed in the [Home Page](https://github.com/raaifr/SkeduleDocu/wiki/Home-Page) sorted by day, week and monthly dues since this is a future enabled category<span id="a1">[[1]](#f1)</span>. Once completed users can mark the items completed which will display a check mark next to it indicating completion.

<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/37863c50-e0d3-4568-9fbf-2632cf4dd2b7" width="350">

&nbsp;<br>
# Task Priority Indicators

<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/39c40024-7ee7-4f34-95eb-b90952e98ce1" width="150">
&nbsp;<br>

* **Must Complete** – Black background with White Text. This Indicates the highest priority for a todo item throughout the application. Treated almost as equally as an assignment. Specialized notifications will be displayed for this type of todo items instead of the normal todo task notification.

* **High** – Light Red background with Black Text. This level of priority indicates the item is of importance but does not need special notification for it.

* **Medium** – Light Amber background with Black Text. This level of priority indicates the item needs completion but does not need high attention nor special notification for it.

* **Low** – Light Blue background with Black Text. This level of priority indicates the item is of low importance.

&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/note.svg">
>   <img alt="Note" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/note.svg">
> </picture><br>
>
> Notifications for High, Medium and low Priority Tasks will be aggregated.
&nbsp;<br>

&nbsp;<br>
# Add Todo Item
To add a todo item, click the circular plus button on the right bottom corner of the screen. This will navigate to the add todo item page. 
&nbsp;<br>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/70d3e193-bb4e-43c5-b159-3e6b92461d2c" width="350">
&nbsp;<br>
A title is a must and required for the todo item to be saved. However, the user can choose to either give the todo item a description or leave the description field blank. A maximum of 255 characters including blank spaces are allowed in the description field.

Priority can be selected ranging from must complete to low depending on the urgency of the work. Priority of tasks are detailed in [Task Priority](https://github.com/raaifr/SkeduleDocu/wiki/_new#task-priority-indicators) section above.

Checking the repeating task will reveal additional option to select the frequency of the repetition. This will save the task as a repeating task and will continue to be repeated on the frequency selected. For example, if a Task is saved to be repeated every Monday, each Monday the task will be added to the selected day to the todo item list and will reflect in the Calendar summary as well as home page if settings allow. Any repeating task across the application behaves in a similar manner.

Checking the add to my schedule will reveal options to select the time slot the task will be added to as well as the event duration.
&nbsp;<br>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/e9b491ed-4f55-4b7d-92f1-1622cc1dcbba" width="350">
&nbsp;<br>

By default, the current time is set as the time slot value. If the current time is out of the [Daily Schedule Range] either on the lower end or on the higher end, it is capped to fit within range. To change the time slot or if a more precise time selection is desired (i.e., 9:30), click on the time text to select the desired time and the subsequent save action will add the item to the latter selected time slot. Time slot conflicts are inferred as below:

<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/84f14d80-cfa8-4c07-96e0-34b81a6ad3ff" width="350">

In the above example, Event-X already exists in the schedule prior to adding a todo item. Event A, B and C are three possible events arising from adding Todo Item D. Since all three events (A,B and C) has their begining and/or ending within the time slot of Event-X, neither of the three events A,B and C will be allowed to be added to the schedule.

Event duration dictates how long the event will last in the course of the day and hence will affect the how many slots or the slot area occupied by the task in the schedule view. Clicking on the even duration will allow the users to input more precise times if required. However, the field only accepts hours in decimals.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/example.svg">
>   <img alt="Example" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/example.svg">
> </picture><br>
>
> 1hr 30mins will be input as 1.5<br>
1hr 45mins will be input as 1.75<br>
45 mins will input as 0.75

&nbsp;<br>

Tags help the users manage todo tasks in a more effective way. Tags will allso pave way for future improvements such as search and categorization of todo tasks.

&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> Users must click the tick &nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/5859b056-0d2b-48f1-b844-f1928d10f3e7" width="16">&nbsp; icon located at the top right corner of any add/edit page to save any item. Clicking the back button or any other navigation means will NOT save the item.
&nbsp;<br>

&nbsp;<br>
# Todo item Status
To mark an item as completed, click the three dots [&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/6f082e27-8b98-4417-98e2-b7afe2a68a1b" width="16">&nbsp;] at the top right corner of the todo item card and click "mark as completed". To reverse this action simply click on the three dots at the top right corner of the todo item card and click "mark incomplete".

<div>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/114600b7-5f5f-4ea3-badd-bced96cc133c" width="350">
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/6190b3f8-9253-412b-9936-bf311c8a3a57" width="350">
</div>

&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/note.svg">
>   <img alt="Note" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/note.svg">
> </picture><br>
>
> Items marked as complete cannot be edited further unless they are reverted to incomplete status.
&nbsp;<br>

&nbsp;<br>
# Edit Todo item
To edit a todo item, click the three dots [&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/6f082e27-8b98-4417-98e2-b7afe2a68a1b" width="16">&nbsp;] at the top right corner of the todo item card and click edit item which will then navigate to edit todo item page. This option will not be available if the todo item is marked complete.

<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/bf4ea8b4-935d-455d-a2ed-c81a2576f346" width="350">
&nbsp;<br>

The title is required for the todo item to be saved. The user can choose to either add a description or remove the previous description. A maximum of 255 characters including blank spaces are allowed in the description field.

Priority can be switched ranging from must complete to low depending on the urgency of the work. Priority of tasks are detailed in [Task Priority](https://github.com/raaifr/SkeduleDocu/wiki/_new#task-priority-indicators) section above.

Checking the repeating task will reveal additional option to select the frequency of the repetition if not already being repeated. This will save the task as a repeating task and will continue to be repeated on the frequency selected. If the selected frequency is changed on a previsouly repeating task, the task will follow the new frequency repetition from the time it is saved. Any repeating task across the application behaves in a similar manner.

&nbsp;<br>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/792fbc95-b7da-4ff9-9f06-81b9a71e89dd" width="350">
&nbsp;<br>

Checking the add to my schedule will reveal options to select the time slot the task will be added to as well as the event duration. This option **will NOT** indicate the current status of the saved item in the schedule. It will only allow the user to add the item to the schedule slot selected. The page will however, present the user with any existing schedule conflicts that arise when the time slot is selected.

By default, the current time is set as the time slot value. If the current time is out of the [Daily Schedule Range] either on the lower end or on the higher end, it is capped to fit within range. To change the time slot or if a more precise time selection is desired (i.e., 9:30), click on the time text to select the desired time and the subsequent save action will add the item to the latter selected time slot. Any time slot conflicts are presented to the user as an error and users will not be able to save the todo item unless the cause of the error is addressed. 

Event duration dictates how long the event will last in the course of the day and hence will affect the how many slots or the slot area occupied by the task in the schedule view. Clicking on the even duration will allow the users to input more precise times if required. However, the field only accepts hours in decimals.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/example.svg">
>   <img alt="Example" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/example.svg">
> </picture><br>
>
> 1hr 30mins will be input as 1.5<br>
1hr 45mins will be input as 1.75<br>
45 mins will input as 0.75

&nbsp;<br>

Tags help the users manage todo tasks in a more effective way. Tags will allso pave way for future improvements such as search and categorization of todo tasks. Tags can be added or removed according to user preference without any penalty in the `current release`.

&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> Users must click the tick &nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/5859b056-0d2b-48f1-b844-f1928d10f3e7" width="16">&nbsp; icon located at the top right corner of any add/edit page to save any item. Clicking the back button or any other navigation means will NOT save the item.
&nbsp;<br>

&nbsp;<br>
# Delete Todo Item
To delete a todo item, click the three dots [&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/6f082e27-8b98-4417-98e2-b7afe2a68a1b" width="16">&nbsp;] at the top right corner of the todo item card and click delete. The application will then prompt the user with a confirmation dialog for the operation. Check the “I am aware this action cannot be undone” box and users will be allowed to delete the selected item. Application will not continue with the delete operation unless this checkbox has been checked by the user.

<div>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/848b040b-59b0-405b-978b-f124039a64cd" width="350">
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/f6c8f90f-07fd-45bf-b822-eb6b5c65d0db" width="350">
</div>

&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/danger.svg">
>   <img alt="Danger" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/danger.svg">
> </picture><br>
>
> All delete operations across the application is permanent and irreversible. Deleted items are irrecoverable and this operation is not undoable. 
&nbsp;<br>

&nbsp;<br>
&nbsp;<br>
**Footnotes**
1. <span id="f1"></span> A future Enabled category means users can select a future date on the calendar and add items to that date for that category.[⏎](#a1)