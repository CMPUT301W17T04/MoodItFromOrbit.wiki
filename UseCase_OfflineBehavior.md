[Return Home](https://github.com/CMPUT301W17T04/MoodItFromOrbit/wiki)
##Offline Behavior

***
####US 06.04.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">Get online update</th>
</tr>
<tr>
<td align="center">Participating Actors</td>
<td align="left">individual user</td>
</tr>
<tr>
<td align="center">Goals</td>
<td align="left">Check if the user is currently offline or not, if offline, update MoodList when connect online</td>
</tr>
<tr>
<td align="center">Triggers</td>
<td align="left">Once detects connected online, synchronized MoodList content</td>
</tr>
<tr>
<td align="center">Pre-Condition</td>
<td align="left">Can add, edit, or delete MoodList when offline and save a local MoodList</td>
</tr>
<tr>
<td align="center">Post-Condition</td>
<td align="left">Once connected online, synchronize by posting the local MoodList to replace server side one</td>
</tr>
<tr>
<td align="center">Basic Flow</td>
<td align="left">
<ol>
<li>Detect offline, save MoodList in local</li>
<li>Detect oneline, synchronize MoodList to server side</li>
</ol>
</td>
</tr>
<tr>
<td align="center">Alternate Flows</th>
<td align="left">N/A</th>
</tr>
<tr>
<td align="center">Exceptions</th>
<td align="left">Same exceptions as add, edit, or delete MoodList</th>
</tr>
<tr>
<td align="center">Qualities</th>
<td align="left">
<ol>
<li>Should be able to save temporary MoodList on local and add, edit and delete them</li>
<li>Synchronization must be fast enough for large amount of mood changes when connected online</li>
</ol>
</th>
</tr>
</tbody>
</table>