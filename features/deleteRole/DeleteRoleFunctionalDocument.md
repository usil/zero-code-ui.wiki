# Delete role: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| zero-code-ui | feature_016 | web          | delete role  |

An admin can delete a role.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/12d7GeuPI1DtpuJXLCDlS85bI7dTFDpfg/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/12d7GeuPI1DtpuJXLCDlS85bI7dTFDpfg/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:22](https://drive.google.com/file/d/12d7GeuPI1DtpuJXLCDlS85bI7dTFDpfg/view?t=22s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:2112/dashboard/auth/roles` |

### Flow chart

Video timestamp: [0:35](https://drive.google.com/file/d/12d7GeuPI1DtpuJXLCDlS85bI7dTFDpfg/view?t=35s)

<!-- @startuml
start
:User wants to delete a role;
:User goes to the roles page in the zero-code platform;
:In the roles table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a role is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:roles list gets updated;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1Rl4Jx5KxsjdnFmiw1pGplrDzcXsPs4Oq)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
