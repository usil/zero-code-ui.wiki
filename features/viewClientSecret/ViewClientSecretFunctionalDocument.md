# View client secret: Functional document

| app          | feature id  | feature type | feature name       |
| :----------- | ----------- | :----------- | :----------------- |
| zero-code-ui | feature_010 | web          | view client secret |

An admin views the roles of a client.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1iwcGLduiw1CLdBOShWVn6rhXeSl4Hhof/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1iwcGLduiw1CLdBOShWVn6rhXeSl4Hhof/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/1iwcGLduiw1CLdBOShWVn6rhXeSl4Hhof/view?t=20s)

| Local                                |
| ------------------------------------ |
| `http://localhost:4200/auth/clients` |

### Flow chart

Video timestamp: [0:40](https://drive.google.com/file/d/1iwcGLduiw1CLdBOShWVn6rhXeSl4Hhof/view?t=40s)

<!--@startuml
start
:User wants to view a client secret access;
:User goes to the clients page in the zero-code platform;
:User clicks on the secret key button in one of the rows of the clients table;
:The endpoint to get the client secret gets called;
if(Return an error) then (yes)
:Shows an error;
stop
endif
:A pop up with the client secret appears;
:User closes the pop-up clicking in close;
stop
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1zuiXffJe4-lkIHVYgqKLGUDA5wamq1a_)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
