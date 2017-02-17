[Return Home](https://github.com/CMPUT301W17T04/MoodItFromOrbit/wiki)
# UseCases for Mood Following and Sharing
======

# US 05.01.01
|       NAME         |      GET FOLLOW       |
| ------------------ |:---------------------:|
|Participating Actors|          Users        |
|      Goals         |Let another participant to follow their most recent mood event.|
|     Triggers       |User choosing the "follow" button|
|   Pre-Condition    |User knows that which one is the most recent mood|
|   Post-Condition   |Application displays the most recent mood event in the following list|
|    Basic Flow      |1. User chooses to open a mood event. 2. User clicks Follow to finish. 3. The mood event is added into the following list.|
|   Alternate Flows  |Waiting for the other user to confirm|
|     Exceptions     |User does not open any mood event.|
|     Qualities      |Able to find that if a mood event is not following successfully.| 
---
# US 05.02.01
|       NAME         |       Permission to follow        |
| ------------------ |:---------------------------------:|
|Participating Actors|          Individual User          |
|      Goals         |To grant some other participant can follow individual user's mood event.|
|    Triggers        |User clicks the "Share" button|
|   Pre-Condition    |The individual user must has at least one mood event, and he/she wants to share it.|
|   Post-Condition   |Some other users can see and follow this individual user's mood event.|
|    Basic Flow      |1.The user write a mood event. 2.The local user chooses the another user to share with 3.click the "Share" button|
|   Alternate Flows  |       N/A        |
|     Exceptions     |If user does not choose anyone to share with, or user does not write any mood event.|
|     Qualities      |If user already click the share button, then he/she cannot click it again.| 
---
# US 05.03.01
|       NAME         |       View List      |
| ------------------ |:-------------------:|
|Participating Actors|   Individual User   |
|      Goals         |To view the list of the most recent mood events which from authorized user, and the mood event is sorted as a chronological order|
|    Triggers        |User chooses the "Events" button|
|   Pre-Condition    |User chooses at least one users to grant|
|   Post-Condition   |Jump to the List of mood events, and the list are sorted by date and time|
|    Basic Flow      |click the "Events" button|
|   Alternate Flows  |       N/A        |
|     Exceptions     |The user does not has any other authorized user|
|     Qualities      |Application should displays the notification when this user does not has any authorized users, and the events should be sorted as a chronological order| 
---
# US 05.04.01
|       NAME         |       Filter by most recent week        |
| ------------------ |:---------------------------------------:|
|Participating Actors|              Individual User            |
|      Goals         |View the mood following list which is showing the mood events posted in the most recent week only|
|    Triggers        |Individual user click the "Filter" button in the following list|
|   Pre-Condition    |At least one mood event is posted in the most recent week|
|   Post-Condition   |The list can shows the mood events in the most recent week|
|    Basic Flow      |1.open the following list 2.click the "Filter" button 3.Application shows the selected list|
|   Alternate Flows  |       N/A        |
|     Exceptions     |If can not find at least one mood events in the most recent week in the list|
|     Qualities      |1.The selected events should ordered by date and time. 2.There should have some notification if there can not find any mood events 3. The "Filter" button can also sort the list by some other requirement| 
---
# US 05.05.01
|       NAME         |       Particular Filter       |
| ------------------ |:-----------------------------:|
|Participating Actors|       Individual User         |
|      Goals         |View the mood following list which is only showing the mood events with a particular emotional state|
|    Triggers        |Individual user click the "Filter" button with a particular emotional state in the following list|
|   Pre-Condition    |At least one mood event is posted with the particular emotional state|
|   Post-Condition   |The list can shows all of the mood events with the particular emotional state|
|    Basic Flow      |1.open the following list 2.click the "Filter" button with particular emotional state 3.Application shows the selected list|
|   Alternate Flows  |       N/A        |
|     Exceptions     |Can not find at least one mood events with the particular emotional state in the list|
|     Qualities      |1.The selected events should ordered by date and time. 2.There should have some notification if there can not find any satisfactory mood events 3. The "Filter" button can also filter the list by some other requirements| 
---
# US 05.06.01
|       NAME         |       Filter by Reason      |
| ------------------ |:-----------------------------:|
|Participating Actors|       Individual User         |
|      Goals         |View the mood following list which is only showing the reason of mood with given word|
|    Triggers        |Individual user click the "Filter" button and type in some word|
|   Pre-Condition    |At least one mood event is posted with reason,and the user type some word in the input line|
|   Post-Condition   |The list can shows all of the particular reason of mood events |
|    Basic Flow      |1.open the following list 2.click the "Filter" button and type a word in input line 3.Application shows the selected list of reasons|
|   Alternate Flows  |Waiting for the system to read and to affirm the correct given word.|
|     Exceptions     |Can not find at least one reason of the mood event with the inputted word|
|     Qualities      |1.The selected events be ordered by date and time. 2.There should have some notification if there can not find any satisfactory mood events 3. The "Filter" button can also filter the list by some other requirements| 
---