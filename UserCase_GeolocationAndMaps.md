***User Cases for Geolocation and Maps***
####US 06.01.01
| Name   | getGeolocation |
--- | --- |
| Participating Actors   | Users      
| Goals | Add geolocation tag under the mood     
| Triggers | Request to get current geolocation from implemented API
| Pre-Condition | On create Mood view, has the checkbox to decide whether get geolocation or not |
| Post-Condition | if checked, show the geolocation under the mood in mood detail view |
| Basic Flow | <ol><li>On create mood view, has a clickable checkbox for get geolocation</li>   <li>User clicks the check box</li>   <li>After click create mood, has geolocation displayed on mood detail view</li>|
| Alternate Flows | <ol><li>On create mood view, has a clickable checkbox for get geolocation</li><li>User doesn't click geolocation checkbox</li>  <li>After click create mood, no geolocation information displayed on mood detail view</li></ol> |
| Exceptions | N/A |
| Qualities | <ol><li>Each mood has geolocation field not null when get geolocation</li>  <li>If not check geolocation checkbox, each mood's geolocation field is null and not showing in the views</li></ol> |

####US 06.02.01
<table>
<tbody>
<tr>
<th align="center">Name</th>
<th align="left">Mood History Map</th>
</tr>
<tr>
<td align="center">Participating Actors</th>
<td align="left">Users</th>
</tr>
<tr>
<td align="center">Goals </th>
<td align="left">Map view of the user's mood history for which moods has geolocation field not null</th>
</tr>
<tr>
<td align="center">Triggers</th>
<td align="left">click button in the user's mood history list</th>
</tr>
<tr>
<td align="center">Pre-Condition</th>
<td align="left">Showing mood history in list view</th>
</tr>
<tr>
<td align="center">Post-Condition</th>
<td align="left">Showing mood history in map view for moods have geolocations field not null</th>
</tr>
<tr>
<td align="center">Basic Flow</th>
<td align="left">
<ol>
<li>In mood history view, has a clickable map button</li>
<li>Click on map button</li>
<li>Transfer to map view shows all moods that have geolocation field filled</li>
</ol>
</th>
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
<li>Mood geolocations are able to show on the map</li>
<li>View transfer must be fast enough for large amount of mood history</li>
<li>When hover on a mood geolocation, shows the emotional states</li>
</ol>
</th>
</tr>
</tbody>
</table>



