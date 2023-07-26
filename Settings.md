To access the settings page, open the application and after the initial authentication, you will be directed to the homepage. Click the cog icon (&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/560a3827-9ac9-4b13-b239-99a63a659f3a" width="16">&nbsp;) at the top right corner.
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> All changes to any of the settings presented in this section take effect immediately therefore users must take caution while modifying settings. No means of restoration or resetting the item are provided via the application.
&nbsp;<br>

## Contents  
### General
* [Enable Biometrics Authentication](#enable-biometrics-authentication)
* [Automatic Dark Mode](#automatic-dark-mode)
* [Persistent Dark Mode](persistent-dark-mode)
* [Calendar Events Summary](calendar-events-summary)

### Presets
* [Enable Biometrics Authentication](#enable-biometrics-authentication)
* [Water Intake Units](#water-intake-units)
* [Water Intake Target](#water-intake-target)
* [Day Planner Range](#day-planner-range)
* [Assignment Due Date Warning](#assignment-due-date-warning)
* [Enable Sunnah Prayers](#enable-sunnah-prayers)
* [Regular Sunnah Prayers](#regular-sunnah-prayers)
* [Default Currency](#default-currency)

### Background
* [Educational Institutes](#educational-institutes)
* [Long Term Medications](#long-term-medications)

### Account
* [Logout](#logout)
* [Reset Password](#reset-password)
* [Delete My Account](#delete-my-account)

### Application
* [Terms of Service](#terms-of-service)
* [Privacy Policy](#privacy-policy)
* [Application Version](#application-version)


&nbsp;<br>
# General
### Enable Biometrics Authentication
This will prompt the user to scan their preferred choice of biometrics for application use on startup. However, a successful first login must precede before biometrics login is available. User must ensure they have setup biometrics on the device in order for this option to be available. See [biometrics authentication](https://github.com/raaifr/SkeduleDocu/wiki/Authentication#biometric-authentication) for more details.

### Automatic Dark Mode
Automatic dark mode will follow the system clock to swap the standard color scheme of the app screen for a darker color scheme to help with lower light levels during night hours. The application will consider night hours starting from 6pm to 6am. 
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/note.svg">
>   <img alt="Note" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/note.svg">
> </picture><br>
>
> There is ongoing developments to make this feature as dynamic as possible by taking in to account actual sunrise and sunset timings as well as daylight hours into account. An update will be released in the near future to address this issue.
&nbsp;<br>


### Persistent Dark Mode
Persistent dark mode will always use the dark color scheme as the applications default theme. This can help photosensitive users. This setting is not available when automatic dark mode is enabled.

### Calendar Events Summary
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/470ac783-95c3-476d-abdd-de800997c0df" width="350">

Calendar event summary shows which events will be shown in the calendar page. If all options are selected all three event types (i.e., events from the schedule, Todo items, and assignments) are shown. By default, only todo items and assignments are selected to be shown in the calendar page. Users can toggle which items they want to be presented with in the calendar page with this setting.

&nbsp;<br>
# Presets
Listed under this section will be all the presets with regards to data entry in the application. Settings here will reflect, if relevant, the input types and input availability in different screens and sections of the application.

&nbsp;<br>
### Water Intake Units
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/e69f75ce-f51f-40d7-a1e3-9d86139d9133" width="350">

Water intake unit selection determines the measure of [water intake] target as well as water intake recording for each day. Three units of measure are available to selection; glasses, liters and bottles. Changing the intake unit here will adapt both the water intake target and water recordings to the proper unit.

### Water Intake Target
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/e6bcfad3-5615-4b72-8950-1ac4ff26fa35" width="350">

This option allows users to set a target for [water intake] for each day. This measure determines the scale number presented as inputs in the water intake recording. 

### Day Planner Range
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/0a3103ef-53cc-4934-94fe-197bec2218fa" width="350">

This is global range for daily [schedule planning](https://github.com/raaifr/SkeduleDocu/wiki/Schedule). The upper and lower limits define the available range for daily schedule planning. When adding any item to the schedule, the application will cross check the time slot with this range and if the selected time slot is not in this range, the time slot is capped to fit into this range. Therefore, it is imperative that users fix this range to the timing they normally work in.

### Assignment Due Date Warning
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/2fa67d36-fd2f-402a-8036-9a6a73e6f9a7" width="350">

Assignment due date warning provides the user with a way of reminding themselves of upcoming assignment due dates in a customized way. Normally the application will only remind the user only on the day of the assignment. Due date warning feature will allow the user to set buffer ahead of a due date universally which the app would notify the user from the [assignment](https://github.com/raaifr/SkeduleDocu/wiki/Assignments) due date. Users can increment the number using the +/- buttons or click the number to enter any desired value. This value must be a whole number and any decimal values will be rounded off to the nearest whole number when notifications are calculated.

### Enable Sunnah Prayers
If the users wish to record if they have performed the sunnah prayers related to the compulsory prayers that are performed before and/or after every compulsory prayer, they can enable this option. This will show a check item in the add prayers page named "Attached Sunnah Prayed" to indicate the related sunnah prayers were performed for the related compulsory prayer. See [Add Prayer](https://github.com/raaifr/SkeduleDocu/wiki/Prayers#add-prayer) for details pertaining to Attached Sunnah Prayers.

### Regular Sunnah Prayers
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/34fc26ab-e23f-4883-b071-8542b54b1579" width="350">
&nbsp;<br>

This is the section to add sunnah prayers that are performed regularly by the user. This will avoid the user repeatedly adding the same prayers every time and save time and effort on the users part leading to a better and more heuristic experience. Users can Add/Edit/Delete regularly performed sunnah prayers here akin to how they would add any prayer in the prayers page. Adding a sunnah prayer here will show a prayer template in the prayers page that the user can check to mark is as performed how they would do a compulsory prayer.

#### Add Sunnah Prayer Template
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/376f2eb5-0929-41a0-8786-007ba3fd6f64" width="350">
&nbsp;<br>

To add a sunnah prayer, click on the circular plus button on the right bottom corner of the screen which will navigate the user to the Add Sunnah Template page. Here users will have to input the prayer name that is to be added. Optionally Users can give a description to the template, however this will not be visible in the prayers page.
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> Users must click the tick &nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/5859b056-0d2b-48f1-b844-f1928d10f3e7" width="16">&nbsp; icon located at the top right corner of any add/edit page to save any item. Clicking the back button or any other navigation means will NOT save the item.
&nbsp;<br>
&nbsp;<br>

#### Edit Sunnah Prayer Template
<div>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/be7d0a2a-4caf-4513-a72e-e04a2230cd10" width="350">
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/f0ee6348-c629-44f8-a79d-d733bda1922e" width="350">
</div>
&nbsp;<br>

To edit a sunnah prayer template, press and hold any item in the sunnah prayers page until the edit, delete icons appear on the prayer item card and Edit Sunnah Prayer is displayed on top of the page. Click the Pencil icon [&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/3a5e953f-918d-4fbc-8b00-707553ad7c98" width="16">&nbsp;] adjacent to the desired item which will navigate the user to the Edit Prayer page.
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> Users must click the tick &nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/5859b056-0d2b-48f1-b844-f1928d10f3e7" width="16">&nbsp; icon located at the top right corner of any add/edit page to save any item. Clicking the back button or any other navigation means will NOT save the item.
&nbsp;<br>
&nbsp;<br>

#### Delete Sunnah Prayer Template
To remove an existing sunnah prayer template, press and hold any prayer in the sunnah prayers page until the edit, delete icons appear on the prayer item card and Edit Sunnah Prayer is displayed on top of the page. Press the Trash can Icon [&nbsp;<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/6304a246-db76-4224-9c25-29bb1129232a" width="16">&nbsp;] corresponding to the item to be deleted. The application will then prompt the user with a confirmation dialog for the operation. Check the “I am aware this action cannot be undone” box and users will be allowed to delete the selected item. Application will not continue with the delete operation unless this checkbox has been checked by the user.
<div>
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/49b5f721-4654-4fe7-95dd-cf2cad910693" width="350">
<img src="https://github.com/raaifr/SkeduleDocu/assets/76399197/dd059456-6d39-4a48-877a-8e2f530409e4" width="350">
</div>
&nbsp;<br>

### Default Currency
Default currency allows the user to preselect the currency in which the expense amount will be added in the expenses page. The current default currency is always displayed at the top of the list. Users can always change the individual currency as desired when adding the expense. 
&nbsp;<br>
> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/note.svg">
>   <img alt="Note" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/note.svg">
> </picture><br>
>
> There is no provision for currency conversion between currencies in the current release. Therefore, in the total calculation, expenses are calculated for the default currency only. Other currency values are not included in any total values. Currency selection for total values will be soon available in the near future.
&nbsp;<br>


&nbsp;<br>
# Background
### Educational Institutes
### Long Term Medications

# Account
### Logout
### Reset Password
### Delete My Account

# Application
### Terms of Service
### Privacy Policy
### Application Version