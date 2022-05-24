# Change client long live token: Functional document

| app          | feature id  | feature type | feature name                         |
| :----------- | ----------- | :----------- | :----------------------------------- |
| zero-code-ui | feature_011 | web          | change client long live token secret |

An admin add or remove a long live token from a client.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1PcxaWevjAA5J2x9lqhDw8HWVDgzS8b3z/view)

### Authorization

Video timestamp: [0:10](https://drive.google.com/file/d/1PcxaWevjAA5J2x9lqhDw8HWVDgzS8b3z/view?t=10s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1PcxaWevjAA5J2x9lqhDw8HWVDgzS8b3z/view?t=25s)

| Local                                          |
| ---------------------------------------------- |
| `http://localhost:4200/dashboard/auth/clients` |

### Flow chart

Video timestamp: [0:40](https://drive.google.com/file/d/1PcxaWevjAA5J2x9lqhDw8HWVDgzS8b3z/view?t=40s)

<!--
@startuml
start
:User clicks on the fifth column button of the clients table;
if(It has a generated long live token?) then (no)
:Calls the api generate token;
:Button changes to "Remove long live token";
:Pop-up with the generated token appears;
else (yes)
:Calls api to remove token;
:Button changes to "Generate long live token";
endif
stop
@enduml
-->

![flow-diagram](https://drive.google.com/uc?export=view&id=1b3JBDfvro5v5rIS7TCYBXluVKncDb1yq)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
