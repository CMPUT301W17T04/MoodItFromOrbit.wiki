[Return Home](https://github.com/CMPUT301W17T04/MoodItFromOrbit/wiki)
###Other Details
======

#### US 02.01.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | TextReason   |
| Participating Actors   | Users          | 
| Goals                  | Express a reason for mood by using words/characters within a textual input when create a new mood      
| Triggers               | When create new mood, displays a inputtable textual box allows user to implement reasons (comments), and can be submitted as comment field for this mood object after pressing "done" button     | 
| Pre-condition          | In the CreateMood view, has a comment box available to input "reasons or comments" |  
| post-condition         | Jumps to Mood dashboard view, has the new mood displayed in the mood list.          |  
| Basic Flow             | <ol align="left"><li>Click "add Mood" in the dropdown menu in mood dashboard to access "create mood" view</li>  <li>In create mood view, input comment or reasons in the comment box</li>   <li>Press "Done" button at bottom to post the information</li></ol> |  
| Alternate Flows        | <ol align="left"><li>Click "profile" view</li>   <li>press a specific mood in the mood list</li>   <li>Jumps to detail view of the mood, has the comment textual box editable</li>   <li>Edit the comment and press "update" button to post the information</li></ol>     |  
| Exceptions             | TextTooLongExceptionsText: length have to be limited to be less than 20 characters or 3 words    |  
| Qualities              | <ol align="left"><li>The reason for the mood should be less than 3 words or 20 characters</li>   <li>Mood can be empty or filled</li></ol> |  


======
#### US 02.02.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | PhotoReason   |
| Participating Actors   | Users          | 
| Goals                  | Express a reason for mood by uploading a photograph when creating a new mood or editing an existing mood       |  
| Triggers               | Press upload button below comment box to trigger image upload   | 
| Pre-condition          | In the CreateMood view, has upload button below comment box  |  
| post-condition         | Jumps to Mood-dashboard view, also has uploaded photograph displayed in MoodDetail view  |
| Basic Flow             | <ol align="left"><li>Click "add Mood" in the dropdown menu in mood dashboard to access "create mood" view</li>  <li>In create mood view, click upload button below comment box to upload a photograph</li>   <li>Press "Done" button at bottom to post the information</li></ol>  |  
| Alternate Flows        | <ol align="left"><li>Click "profile" view</li>   <li>press a specific mood in the mood list</li>   <li>Jumps to detail view of the mood, has the upload button clickable</li>   <li>Edit the comment by uploading a new image and press "update" button to post the information</li></ol>      |  
| Exceptions             | Customer commits a photograph which is larger than limit. See next use case!     |
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### US 02.03.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | PhotoLimit   |
| Participating Actors   | administrator | 
| Goals                  | Limit the size of the photograph which user uploaded      |  
| Triggers               | User exception handler to check the uploaded image. If exceeding size limit, abort action and raise exception message     | 
| Pre-condition          | In createMood view, after choose a local photograph and click upload button   |  
| post-condition         | If photograph size exceeds limit, raise exception message and abort action in the same view   |  
| Basic Flow             | <ol align="left"><li>User choose a photograph from local and press upload button</li><li>Try to upload the photograph in a buffer, check the photo size</li><li>If photo size exceeds 65536 bytes: abort uploading action, raise exception message and clear the buffer. If not exceeding the limit, fill the comment field with the image buffer</li>  |  
| Exceptions             | PhotoSizeTooLargeException: if photograph size exceeds 65536 bytes, raise exception |   
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### US 02.04.01
|                        |              |
| -----------------------|:-------------:|
| Name                   | SocialSituation  |
| Participating Actors   | User | 
| Goals                  | Set mood even to be show how many people User is with    |  
| Triggers               | User posts mood and wants to share how many people they are with     | 
| Pre-condition          | App is open on dashboard |  
| post-condition         | New mood shows how many people User was with    |  
| Basic Flow             | <ol align="left"><li>Users selects Add Mood from dropdown menu</li><li>User enters mood information<\li><li>User can select type of group they are with from the dropdown menu Group</li><li>User presses done</li><li>System creates new mood event that has the type of group they are with<\li>|    
| Qualities              | The dropdown menu should display quickly | 

