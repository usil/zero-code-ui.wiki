# Revoke client: Functional document

| app          | feature id  | feature type | feature name  |
| :----------- | ----------- | :----------- | :------------ |
| zero-code-ui | feature_012 | web          | revoke client |

An admin can revoke a client access.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1T5RavId3l2PPQ5q9ZAJhYAhSovq0bQDl/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1T5RavId3l2PPQ5q9ZAJhYAhSovq0bQDl/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1T5RavId3l2PPQ5q9ZAJhYAhSovq0bQDl/view?t=25s)

| Local                                |
| ------------------------------------ |
| `http://localhost:4200/auth/clients` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1T5RavId3l2PPQ5q9ZAJhYAhSovq0bQDl/view?t=50s)

<!-- @startuml
start
:User wants to revoke a client access;
:User goes to the clients page in the zero-code platform;
switch(In the clients table the users clicks on the button)
case(Revoke button)
 :The revoke endpoint gets called with the options to revoke;
case(Ratify button)
 :The revoke endpoint gets called with the options to ratify;
endswitch
:Clients table gets updated;
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1XDneycHE4GC26No6wL_7OeOswYuCL2BY)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
