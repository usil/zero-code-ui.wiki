# Execute Raw Query: Functional document

| app          | feature id  | feature type | feature name      |
| :----------- | ----------- | :----------- | :---------------- |
| zero-code-ui | feature_019 | web          | execute raw query |

An admin can execute a raw query in the database.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/17xuDVvcFCPEV3ttyeetLLVp-ACfxFQjf/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/17xuDVvcFCPEV3ttyeetLLVp-ACfxFQjf/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:21](https://drive.google.com/file/d/17xuDVvcFCPEV3ttyeetLLVp-ACfxFQjf/view?t=20s)

| Local                                          |
| ---------------------------------------------- |
| `http://localhost:4200/dashboard/auth/clients` |

### Flow chart

Video timestamp: [0:35](https://drive.google.com/file/d/17xuDVvcFCPEV3ttyeetLLVp-ACfxFQjf/view?t=35s)

<!--@startuml
start
:User wants to execute a raw query in the data base;
:User goes to raw query page;
:User fills in the form;
:User clicks on execute query;
:Execute raw query endpoint is called;
if (The endpoint return an error?) then (Yes)
:The error is shown;
stop
else (No)
:The result is shown in the result box;
stop
endif
@enduml-->

![flow-diagram](https://drive.google.com/uc?export=view&id=1CgTN8_8OAUnmB1_AeCJ4qs-tBZO1IFkS)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
