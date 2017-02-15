###Other Details
======

#### User Case 1

|                        |              |
| -----------------------|:-------------:|
| Name                   | ExplanReason   |
| Participating Actors   | Users          | 
| Goals                  | express a reason for mood by using words/characters      
| Triggers               | if the user want to add reason     | 
| Pre-condition          | after the customer done the mood   |  
| post-condition         | Explanation already added          |  
| Basic Flow             | Customer has the idea to commit the reason|  
| Alternate Flows        | ///      |  
| Exceptions             | Customer overwrites the characters     |  
| Qualities              | The reason for the mood should be less than 3 words or 20 characters  Or we have |  


======
#### User Case 2

|                        |              |
| -----------------------|:-------------:|
| Name                   | PhotoReason   |
| Participating Actors   | Users          | 
| Goals                  | express a reason for mood by using photograph         |  
| Triggers               | if the user want to add reason     | 
| Pre-condition          | While the customer choose not express the mood reason by using words   |  
| post-condition         | Photograph option is chosen and uploaded          |  
| Basic Flow             | Customer has the idea to commit the reason  |  
| Alternate Flows        | ///      |  
| Exceptions             | Customer commits a photograph which is larger than limit     |
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### User Case 3

|                        |              |
| -----------------------|:-------------:|
| Name                   | PhotoLimit   |
| Participating Actors   | administrator | 
| Goals                  | Limit the size of the photograph which user uploaded      |  
| Triggers               | if the user photograph uploaded     | 
| Pre-condition          | The photograph size is too larger   |  
| post-condition         | The match size photograph is uploaded    |  
| Basic Flow             | ///  |  
| Alternate Flows        | ///      |  
| Exceptions             | ///  |   
| Qualities              | The photograph size should be less than 65536 bytes | 


======
#### User Case 4

|                        |              |
| -----------------------|:-------------:|
| Name                   | SocialSituation  |
| Participating Actors   | Customer | 
| Goals                  | Give the option for user to choose about their social situation     |  
| Triggers               | If the mood of user is uploaded     | 
| Pre-condition          | customer is asked to choose one situation option |  
| post-condition         | The option is chosen    |  
| Basic Flow             | Different option   |  
| Alternate Flows        | ///      |  
| Exceptions             | ///  |   
| Qualities              | There are different options for user to choose    1.alone   2.with one other person   3.with two to several people  4.with a crowd | 


