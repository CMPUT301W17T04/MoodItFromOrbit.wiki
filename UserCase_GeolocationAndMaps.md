***User Cases for Geolocation and Maps***
####US 06.01.01
| Name   | getGeolocation |
--- | --- |
| Participating Actors   | Customer      
| Goals | Add geolocation tag under the mood     
| Triggers | Request to get current geolocation from implemented API
| Pre-Condition | On create Mood view, has the checkbox to decide whether get geolocation or not |
| Post-Condition | if checked, show the geolocation under the mood in mood detail view |
| Basic Flow | <ol><li>On create mood view, has a clickable checkbox for get geolocation</li>   <li><ul><li>User clicks the check box</li>   <li>After click create mood, has geolocation displayed on mood detail view</li></ul></li>   <li><ul><li>User doesn't click geolocation checkbox  <li>after click create mood, no geolocation information displayed on mood detail view</li></ul></li> |
| Alternate Flows | N/A |
| Exceptions | N/A |
| Qualities | <ol><li>Each mood has geolocation field not null when get geolocation</li>  <li>If not check geolocation checkbox, each mood's geolocation field is null and not showing in the views</li> |



