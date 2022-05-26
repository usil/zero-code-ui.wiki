# Update user roles: Functional document

| app          | feature id  | feature type | feature name           |
| :----------- | ----------- | :----------- | :--------------------- |
| zero-code-ui | feature_014 | web          | update user roles form |

An admin updates the roles of a user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1pMG3DFLAwvEd4hmDaHOeI0jYMGMjvDai/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1pMG3DFLAwvEd4hmDaHOeI0jYMGMjvDai/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:15](https://drive.google.com/file/d/1pMG3DFLAwvEd4hmDaHOeI0jYMGMjvDai/view?t=15s)

| Local                              |
| ---------------------------------- |
| `http://localhost:2112/auth/users` |

### Flow chart

Video timestamp: [0:30](https://drive.google.com/file/d/1pMG3DFLAwvEd4hmDaHOeI0jYMGMjvDai/view?t=30s)

<!-- @startuml
start
:User wants to update the roles of one user;
:User goes to the users page in the zero-code platform;
:User clicks on the update roles button in one of the table rows;
:A pop-up appears with a form to update the user roles;
repeat :Users select a role;
:User clicks on the + button;
:Role gets added to the roles list;
repeat while (User wants to add more roles) is (yes) not (no)
if (user wants to remove a role from the list?) then (yes)
repeat :User clicks on the - button;
:Role gets removed from the list;
repeat while (User wants and can remove roles from the list?) is (yes) not (no)
endif
switch(The user clicks one of the action buttons)
 case(the users presses the cancel button)
  :Pop up is closed;
  stop
 case(the users presses the update button)
  :The update user roles end point is called;
 if(return an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  :users list is updated;
  stop
 endif
 endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1_BOKWLZXub2pbjMACCIlcnjA3PPg0UUx)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
