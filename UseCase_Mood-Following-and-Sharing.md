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
|   Alternate Flows  |       N/A       |
|     Exceptions     |User does not open any mood event.|
|     Qualities      |Able to find that if a mood event is not following successfully.| 
---
# US 05.02.01
|       NAME         |       Permission to follow        |
| ------------------ |:---------------------------------:|
|Participating Actors|          Individual user          |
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
|       NAME         |       ViewList      |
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
|Participating Actors|               |
|      Goals         |               |
|    Triggers        |               |
|   Pre-Condition    |               |
|   Post-Condition   |               |
|    Basic Flow      |               |
|   Alternate Flows  |               |
|     Exceptions     |               |
|     Qualities      |               | 
---
# US 05.05.01
|       NAME         |               |
| ------------------ |:-------------:|
|Participating Actors|               |
|      Goals         |               |
|    Triggers        |               |
|   Pre-Condition    |               |
|   Post-Condition   |               |
|    Basic Flow      |               |
|   Alternate Flows  |               |
|     Exceptions     |               |
|     Qualities      |               | 
---
# US 05.06.01
|       NAME         |               |
| ------------------ |:-------------:|
|Participating Actors|               |
|      Goals         |               |
|    Triggers        |               |
|   Pre-Condition    |               |
|   Post-Condition   |               |
|    Basic Flow      |               |
|   Alternate Flows  |               |
|     Exceptions     |               |
|     Qualities      |               | 
---