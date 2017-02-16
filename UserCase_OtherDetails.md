###Other Details
======

#### US 02.01.01

|                        |              |
| -----------------------|:-------------:|
| Name                   | ExplanReason   |
| Participating Actors   | Users          | 
| Goals                  | express a reason for mood by using words/characters      
| Triggers               | if the user want to add reason     | 
| Pre-condition          | after the customer done the mood   |  
| post-condition         | Explanation already added          |  
| Basic Flow             | Customer has the idea to commit the reason|  
| Alternate Flows        | N/A      |  
| Exceptions             | Customer overwrites the characters     |  
| Qualities              |The reason for the mood should be less than 3 words or 20 characters (\)or use the Photograph|  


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


