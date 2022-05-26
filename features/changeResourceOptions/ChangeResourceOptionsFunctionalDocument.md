# Change resource options: Functional document

| app          | feature id  | feature type | feature name               |
| :----------- | ----------- | :----------- | :------------------------- |
| zero-code-ui | feature_006 | web          | edit resource options form |

An admin changes the options of an application resource.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/12QV7vr7fxb5hpvPcsIQaoNbijOaeI_Lp/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/12QV7vr7fxb5hpvPcsIQaoNbijOaeI_Lp/view?t=6s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/12QV7vr7fxb5hpvPcsIQaoNbijOaeI_Lp/view?t=20s)

| Local                                           |
| ----------------------------------------------- |
| `http://localhost:2112/dashboard/auth/resource` |

### Flow chart

Video timestamp: [0:40](https://drive.google.com/file/d/12QV7vr7fxb5hpvPcsIQaoNbijOaeI_Lp/view?t=40s)

<!--
@startuml
start
 :User clicks ont the button options in the resources table;
repeat
 if(User wants to?) then (Adds a new option)
  :User enters a new option;
  :User clicks on the + button;
 else (Remove an option)
  :User clicks on the - button on the desired option;
endif
repeat while (Add or remove more options?)
repeat
if (User clicks an action button) then (Clicks on cancel button)
 :Closes the pop-up;
 stop
else (Clicks on update button)
 :Calls the api to update the resource options;
 :Calls for the updated resource options;
endif
repeat while (Returns an error) is (yes) not (no)
 :Closes the pop-up;
stop
@enduml
-->

![flow-diagram](https://drive.google.com/uc?export=view&id=1ZRmHPR9itCiqUwDXr8Lu83bdIoVJUe_k)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
