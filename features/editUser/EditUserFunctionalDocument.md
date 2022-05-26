# Edit users: Functional document

| app          | feature id  | feature type | feature name   |
| :----------- | ----------- | :----------- | :------------- |
| zero-code-ui | feature_013 | web          | edit user form |

Edit user information.

## Authentication

-####LINK/REPLACE####-

## Full functional video

[full video](https://drive.google.com/file/d/1aO6BbDS5qXftvRbBiGDY8JV5Jq522VE1/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1aO6BbDS5qXftvRbBiGDY8JV5Jq522VE1/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:15](https://drive.google.com/file/d/1aO6BbDS5qXftvRbBiGDY8JV5Jq522VE1/view?t=15s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:2112/dashboard/auth/roles` |

### Flow chart

Video timestamp: [0:25](https://drive.google.com/file/d/1aO6BbDS5qXftvRbBiGDY8JV5Jq522VE1/view?t=25s)

<!-- @startuml
start
 :User wants to edit one user;
 :User goes to the users page in zero-code platform;
 :In the users table list the user clicks on the edit button in one of the rows;
 :A pop up with the form to update the user appears;
 repeat :The user fills in the form;
 :The form values get validated;
 repeat while (All of the inputs are valid) is (no) not (yes)
 switch(The user clicks one of the action buttons)
 case(the users presses the cancel button)
  :Pop up is closed;
  stop
 case(the users presses the update button)
  :The update user end point is called;
 if(return an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  :users list is updated;
  stop
 endif
 endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1FWy2kPXTom30QCxSXkQT57ajo8g9pbj2)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 15 May 2022  |
