[Return Home](https://github.com/CMPUT301W17T04/MoodItFromOrbit/wiki)
##User Cases for Moods
***
####US 01.01.01
<table>
<tbody
<tr>
<th align="center">Name</th>
<th align="left">AddUserMood</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Individual user </td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Allows the user to add an event which requires the current date
and time along with an emotional state the user chooses. Optionally a trigger and a social
situation such as alone/ with a group etc </td>
</tr>   
<tr>
<td align="center">Triggers</td>
<td align="left">User choosing the add a mood button</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User knowing what mood to add to the mood history.</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Application displays the mood event in the mood history</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>On create mood view, user chooses add an event</li>   
<li>User fills out the required and optional information (mood, trigger, social situation)</li>  
<li>User clicks Done with finished</li> 
<li>Mood event is updated and shown in the mood history screen</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</td>
<td align="left">
<ol>
///
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left"><pre>2 if user does not fill out required fields (mood)                       
2.1 System will display pop up requesting user to fill out required fields</pre></td>
</tr>
<tr>
<td align="center">Qualities</td>
<td align="left">
<ol>
<li>Able to detect if required fields are filled out</li>  
</ol>
</td>
</tr>
</tbody>
</table>

***
####US 01.02.01 + US 01.03.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">MoodStates</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Individual user</td>
</tr>
<tr>
<td align="center">Goals </td>
<td align="left">To allow the user to choose from multiple emotional states (
anger, confusion, disgust, fear, happiness, sadness, shame, surprise, and more if time allows) with a unique emoticon and color to identify them.</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Shown when user creates a mood event</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User knows which mood they want to choose</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Displaying users chosen emotional state and emoticon</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>On create mood view, user chooses add an event</li>
<li>When filling out mood, a list is given of emotional states and user chooses one</li>
<li>User clicks Done when finished</li>
<li>Displays mood in feed</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</td>
<td align="left">N/A</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left"><pre>2 Users emotional state is not there
2.1 System prompt to contact development team to add in mood</pre></td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Fixed number of emotional states with emoticons and colors to uniquely identify them</li>
</ol>
</td>
</tr>
</tbody>
</table>

***
####US 01.04.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">ViewMoodEvent</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">For user to be able to see any mood event they choose in their feed</td> </td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User clicks on a mood event it will display all details</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Knowing whose mood event user wants to view</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Displaying chosen mood event to user</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User chooses a mood event from their feed</li>
<li>System displays mood event with all relevant information</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Exceptions</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>///</li>
</ol>
</th>
</tr>
</tbody>
</table>

***
####US 01.05.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">EditMoodEvent</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Allow user to edit any fields of a mood event they previously created</td> </td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User clicks edit on a view they are currently viewing</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Knowing what mood to change their mood event to</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Displays newly created mood event in feed</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User views a mood and decides to edit</li>
<li>Clicks on edit button</li>
<li>Changes fields</li>
<li>Clicks Done to save changes</li>
<li>System updates and displays in feed</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Exceptions</th>
<td align="left"><pre>4. User chooses to not edit mood event
4.1 User can click cancel 
4.2 System will prompt "are you sure?" with options (Yes or No) 
4.3 System takes user back to feed </pre></th>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>User can change information offline and when internet is connected will
update their information</li>

</ol>
</th>
</tr>
</tbody>
</table>
***
####US 01.06.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">DeletMoodEvent</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left"></td>For user to delete any moods they created</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User click the delete on the view</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Knowing what mood the user want to delete</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Remove the view of the deleted mood</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User views a mood and decides delete it or not</li>
<li>Clicks on delete button</li>
<li>Clicks to ensure the delete action</li>
<li>System updates and displays in feed</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Exceptions</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>User can change information offline and when internet is connected will
update their information</li>

</ol>
</th>
</tr>
</tbody>
</table>

