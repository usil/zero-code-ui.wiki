# Create resource: Functional document

| app          | feature id  | feature type | feature name         |
| :----------- | ----------- | :----------- | :------------------- |
| zero-code-ui | feature_002 | web          | create resource form |

An admin creates application resource.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1Cab9sPFwuTNUB3p0AsMlVbI8cmU0xRGb/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1Cab9sPFwuTNUB3p0AsMlVbI8cmU0xRGb/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:15](https://drive.google.com/file/d/1Cab9sPFwuTNUB3p0AsMlVbI8cmU0xRGb/view?t=15s)

| Local                                           |
| ----------------------------------------------- |
| `http://localhost:4200/dashboard/auth/resource` |

### Flow chart

Video timestamp: [0:30](https://drive.google.com/file/d/1Cab9sPFwuTNUB3p0AsMlVbI8cmU0xRGb/view?t=30s)

<!-- @startuml
start
:User wants to create an application resource;
:User goes to application resource in the eventhos plataform;
:User clicks in the add resource button;
:Pop up with the form appears;
repeat :User fills in the form;
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the create button)
:User clicks on the create system button;
:The end point to create an application resource is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Application resource list gets updated;
endif
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1SO7dFOYMwOZcmbr_gXGrLegTTJiEJigL)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
