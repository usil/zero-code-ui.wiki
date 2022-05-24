# Delete client: Functional document

| app          | feature id  | feature type | feature name  |
| :----------- | ----------- | :----------- | :------------ |
| zero-code-ui | feature_017 | web          | delete client |

An admin can delete a client.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/16ayU3ZU_i-zJVruhv8qqIp4vX5yowGp3/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/16ayU3ZU_i-zJVruhv8qqIp4vX5yowGp3/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:15](https://drive.google.com/file/d/16ayU3ZU_i-zJVruhv8qqIp4vX5yowGp3/view?t=15s)

| Local                                          |
| ---------------------------------------------- |
| `http://localhost:4200/dashboard/auth/clients` |

### Flow chart

Video timestamp: [0:30](https://drive.google.com/file/d/16ayU3ZU_i-zJVruhv8qqIp4vX5yowGp3/view?t=30s)

<!--@startuml
start
:User wants to delete a client;
:User goes to the clients page in the zero-code platform;
:In the clients table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a client is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:Clients list gets updated;
stop
endswitch
@enduml-->

![flow-diagram](https://drive.google.com/uc?export=view&id=1rGA4IAdCbi9gU-P1Kw32ZbUS89zwcu7r)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
