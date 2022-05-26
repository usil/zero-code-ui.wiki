# User login: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| zero-code-ui | feature_001 | web          | login form   |

Login with an username and a password into the zero code platform.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/190Z1MwKfhgR4EnHtm7mlwpD5_Oc_cTyw/view)

### Authorization

No authorization required.

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/190Z1MwKfhgR4EnHtm7mlwpD5_Oc_cTyw/view?t=20s)

| Local                         |
| ----------------------------- |
| `http://localhost:2112/login` |

### Flow chart

Video timestamp: [0:35](https://drive.google.com/file/d/190Z1MwKfhgR4EnHtm7mlwpD5_Oc_cTyw/view?t=35s)

<!-- @startuml
start
 :User wants to login into the zero-code platform;
 :User goes to the login page;
repeat :User fills the form;
 :User click on the enter button;
repeat while (The platform receives an error) is (yes) not (no)
 :User enters into the platform;
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1kL2Go1dAzbfiTQuYZJSZdnGUCI_z4L2r)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
