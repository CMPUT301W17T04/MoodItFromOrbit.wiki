###Other Details
======

#### US 02.01.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | ExplainReason   |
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
| Goals                  | express a reason for mood by using photograph         |  
| Triggers               | if the user want to add reason     | 
| Pre-condition          | While the customer choose not express the mood reason by using words   |  
| post-condition         | Photograph option is chosen and uploaded          |  
| Basic Flow             | Customer has the idea to commit the reason  |  
| Alternate Flows        | N/A      |  
| Exceptions             | Customer commits a photograph which is larger than limit     |
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### US 02.03.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | PhotoLimit   |
| Participating Actors   | administrator | 
| Goals                  | Limit the size of the photograph which user uploaded      |  
| Triggers               | if the user photograph uploaded     | 
| Pre-condition          | The photograph size is too larger   |  
| post-condition         | The match size photograph is uploaded    |  
| Basic Flow             | N/A  |  
| Alternate Flows        | N/A      |  
| Exceptions             | N/A  |   
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### US 02.04.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | SocialSituation  |
| Participating Actors   | Customer | 
| Goals                  | Give the option for user to choose about their social situation     |  
| Triggers               | If the mood of user is uploaded     | 
| Pre-condition          | customer is asked to choose one situation option |  
| post-condition         | The option is chosen    |  
| Basic Flow             | Different option   |  
| Alternate Flows        | N/A      |  
| Exceptions             | N/A  |   
| Qualities              | There are different options for user to choose    1.alone   2.with one other person   3.with two to several people  4.with a crowd | 


