####US 03.01.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">Unique Profile</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">User</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Allow each user to have unique username</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User starts app and wants to create profile with unique username</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User has app open on login page and knows what username they want</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">User has profile with unique username</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User selects Create New User</li>
<li>User enters requested username</li>
<li>System checks if username has already been taken</li>
<li>System creates new profile with unique username</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">
<ol>
<li>If username is already taken</li>
<li>Tell User to enter new username as the username was already taken</li>
<li>Create profile after valid username is entered</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Block username if it is already taken</li>
<li>Check taken usernames quickly</li>
</ol>
</th>
</tr>
</tbody>
</table>

####US 04.01.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">ShowMoodHistory</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">User</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">View a list of the history of moods sorted in reverse chronological order</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User wants to view their own mood history</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User has app open to mood dashboard</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Display mood history of user in reverse chronological order</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User selects Profile</li>
<li>System displays profile with a list showing the history of the User's moods in reverse chronological order</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">
<ol>
<li>If User has never posted a mood then there will be no mood history</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Display mood history in reverse chronological order</li>
</ol>
</th>
</tr>
</tbody>
</table>

####US 04.02.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">FilterHistoryByRecentWeek</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">User</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Sort mood history by moods posted in the most recent week</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User wants to show only moods from most recent week</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User has app open to Profile</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Display mood history from most recent week</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User selects Previous Week from drop down menu</li>
<li>System displays moods from the most recent week</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">
<ol>
<li>If User has never posted a mood then there will be no mood history</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Display moods from most recent week</li>
</ol>
</th>
</tr>
</tbody>
</table>

####US 04.03.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">FilterHistoryByEmotion</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">User</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Sort mood history by particular emotional state</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User wants to show only moods from a particular emotional state</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User has app open to Profile</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Display moods with particular emotional state</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User selects desired emotional state from drop down menu</li>
<li>System displays moods from the desired emotional state</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">
<ol>
<li>If User has never posted a mood of the desired emotional state, there will be no moods displayed</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Display moods from desired emotional state</li>
</ol>
</th>
</tr>
</tbody>
</table>

####US 04.04.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">FilterHistoryByKeyword</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">User</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Sort mood history by moods whose reason why contains a given word</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">User wants to show only moods whose reason why contains a given word</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">User has app open to Profile</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Display moods whose reason why contains given word</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>User enters desired word in the Filter search bar</li>
<li>User presses search</li>
<li>System displays moods whose reason why contains the desired word</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Exceptions</td>
<td align="left">
<ol>
<li>If the desired word is not found in any moods' reason why, nothing will be displayed</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Display moods whose reason why contains the desired word</li>
</ol>
</th>
</tr>
</tbody>
</table>