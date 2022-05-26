# Delete user: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| zero-code-ui | feature_018 | web          | delete user  |

An admin can delete a user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1TBgT_qw0YrHFCb9rnqcEJqJb0XCwNuQB/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1TBgT_qw0YrHFCb9rnqcEJqJb0XCwNuQB/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/1TBgT_qw0YrHFCb9rnqcEJqJb0XCwNuQB/view?t=20s)

| Local                                   |
| --------------------------------------- |
| `http://localhost:2112/dashboard/users` |

### Flow chart

Video timestamp: [0:33](https://drive.google.com/file/d/1TBgT_qw0YrHFCb9rnqcEJqJb0XCwNuQB/view?t=33s)

<!-- @startuml
start
:User wants to delete a user;
:User goes to the users page in the zero-code platform;
:In the users table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a user is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:users list gets updated;
stop
endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=19fQaBCxy7mc7DZYifNqjjrqny4wVQGq9)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
