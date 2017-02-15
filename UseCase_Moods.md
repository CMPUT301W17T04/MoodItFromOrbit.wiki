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
####US 01.02.01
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
anger, confusion, disgust, fear, happiness, sadness, shame, surprise, and more if time allows)</td>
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
<td align="left">Displaying users chosen emotional state</td>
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
2.1 System prompt to enter unique emotional state</pre></td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Fixed number of emotional states with ability for user to enter their unique emotional state </li>
</ol>
</td>
</tr>
</tbody>
</table>

***
####US 01.03.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">Mood DashBoard Map View</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Every user can see a map of other users' current moods on this DashBoard map view</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Click the map button in the user's mood dashboard list</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Showing all moods includes other uses' moods in a list view</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Showing all moods includes other uses' moods in a map view if a mood has geolocation field not null</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>In mood dashboard list, has a clickable map button</li>
<li>Click on map button</li>
<li>Transfer to map view shows all users' moods that have geolocation field filled</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</td>
<td align="left">N/A</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">N/A</td>
</tr>
<tr>
<td align="center">Qualities</td>
<td align="left">
<ol>
<li>All users' Mood geolocations are able to show on the map</li>
<li>View transfer must be fast enough for large amount of mood history</li>
<li>When hover on a mood geolocation, shows the emotional states and username</li>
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
<th align="left">Recent Mood Map View</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Every user can see a filtered map of other users' recent moods which are within 5 km of my current location</td> </td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Click the recent button in the mood dashboard map view</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Showing all moods includes other uses' moods in a map view if a mood has geolocation field not null</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Only shows the moods that are recent (created within 1 day) and within 5 km of my current location</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>In mood dashboard map view, has a clickable recent button</li>
<li>Click on recent button</li>
<li>Filter moods in the map view shows most recent moods which are created within 1 day and within 5 km of my current location</li>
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
<li>Only users' Mood geolocations that are recent(1 day old and within 5km distance) should be shown on the map</li>
<li>View transfer must be fast enough for large amount of mood history</li>
<li>When hover on a mood geolocation, shows the emotional states and username</li>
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
<th align="left">Recent Mood Map View</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Every user can see a filtered map of other users' recent moods which are within 5 km of my current location</td> </td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Click the recent button in the mood dashboard map view</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Showing all moods includes other uses' moods in a map view if a mood has geolocation field not null</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Only shows the moods that are recent (created within 1 day) and within 5 km of my current location</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>In mood dashboard map view, has a clickable recent button</li>
<li>Click on recent button</li>
<li>Filter moods in the map view shows most recent moods which are created within 1 day and within 5 km of my current location</li>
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
<li>Only users' Mood geolocations that are recent(1 day old and within 5km distance) should be shown on the map</li>
<li>View transfer must be fast enough for large amount of mood history</li>
<li>When hover on a mood geolocation, shows the emotional states and username</li>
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
<th align="left">Recent Mood Map View</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">Users</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Every user can see a filtered map of other users' recent moods which are within 5 km of my current location</td> </td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Click the recent button in the mood dashboard map view</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Showing all moods includes other uses' moods in a map view if a mood has geolocation field not null</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Only shows the moods that are recent (created within 1 day) and within 5 km of my current location</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>In mood dashboard map view, has a clickable recent button</li>
<li>Click on recent button</li>
<li>Filter moods in the map view shows most recent moods which are created within 1 day and within 5 km of my current location</li>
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
<li>Only users' Mood geolocations that are recent(1 day old and within 5km distance) should be shown on the map</li>
<li>View transfer must be fast enough for large amount of mood history</li>
<li>When hover on a mood geolocation, shows the emotional states and username</li>
</ol>
</th>
</tr>
</tbody>
</table>










