# Create role: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| zero-code-ui | feature_003 | web          | create role form |

An admin creates a subject role.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1sc-QfdNbG9Kvhqq498lCgWdpDfbgr7-V/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1sc-QfdNbG9Kvhqq498lCgWdpDfbgr7-V/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:18](https://drive.google.com/file/d/1sc-QfdNbG9Kvhqq498lCgWdpDfbgr7-V/view?t=18s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:4200/dashboard/auth/roles` |

### Flow chart

Video timestamp: [0:40](https://drive.google.com/file/d/1sc-QfdNbG9Kvhqq498lCgWdpDfbgr7-V/view?t=40s)

<!-- start
:User wants to create a role;
:User goes to the roles page in the zero-code platform;
:User clicks in the add role button;
:Pop up with the form appears;
repeat :User fills in the role identifier;
repeat :In the form the users selects one application resource;
 :A list with the options of the applications resource appears;
 repeat :The users check or uncheck one of the options;
 repeat while (Users want to add or remove more options) is (yes) not (no)
 repeat while (Users wants to select other application resource) is (yes) not (no)
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the create button)
:User clicks on the create role button;
:The end point to create a role is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Pop-up is closed;
:Roles list gets updated;
endif
stop
endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1V43zrUrMHGA1kYG0LAcyxnb2quB3db4X)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
