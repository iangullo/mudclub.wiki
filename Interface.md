# MudClub Interface
MudCLub offers a responsive user interface to access the different features.

## Topbar: General menus
Offer Quick access to general navigation usign buttons & dropdowns. Tailored to the user profile.

![Topbar-regular](https://github.com/user-attachments/assets/276fceb0-2203-43df-9c67-6975e2b409f8)

![Topbar-mini](https://github.com/user-attachments/assets/e47a28e2-84fc-4f49-b7da-29f64b8702ae)

## Teams
Access the user's teams for this season or all teams for a specific season. Teams can be created and deleted only by an administrator. They can be managed by their coaches or an administrator.

![Team-show](https://github.com/iangullo/mudclub/assets/30cfd4df-06ae-42ab-a403-f075188511a5)

### Team: Roster

View or edit players that form part of a team.

### Team: Targets
View or edit a team's targets.

![Team-Targets](https://github.com/user-attachments/assets/db38baca-9404-4706-8f98-86a60e5d4b65)

### Team: Plan
View or edit a team training plan per month.

![Team-plan](https://github.com/iangullo/mudclub/assets/87307767/5ca427e4-7300-4c00-bfc6-12dd68073d52)

### Team: Training slots
View training slots assigned to a team (days, times and locations).

### Team: Edit
Change team name, category, division, home-court, applicable rules (conceived for basketball) and coaches.

![Team-edit](https://github.com/iangullo/mudclub/assets/87307767/c2892e33-29b3-4884-a66c-9c7ead61edd4)

### Team: Calendar
View upcoming team events and delete or plan new events.

![Team-Calendar](https://user-images.githubusercontent.com/87307767/230117626-79942e71-3dcc-443f-8824-d1659f2382fd.png)

Events can be either training sessions, matches or holidays.

![Team-new-event](https://github.com/iangullo/mudclub/assets/87307767/38518657-47bf-406e-a1b7-4777d262b4d7)

### Team: Attendance
View team attendance data for the active roster.

### Team: Matches
A match will have an associated location, date, time and opponent. Coaches can attach which players take part in the match, edit the score and, depending on team category applicable rules, plan player outings per period or record stats.
![Team-match](https://github.com/iangullo/mudclub/assets/87307767/6c65dad8-d301-407e-8daa-82d621989eef)

### Team: Training session
A training session will also have associated date & time as well as targets (defensive and offensive).

![Team-train-start](https://user-images.githubusercontent.com/87307767/230017174-4fbd9a41-c624-42fa-952d-dd99e66fda6a.png)

* We can track attendance of team players to each session.

* Each training session is broken down into tasks - shown as an accordion.

![Team-train-task](https://user-images.githubusercontent.com/87307767/230017421-1b851319-0d41-4771-99a1-0c6b04a7d5e8.png)

* All training session fields are editable.

![Team-train-edit](https://github.com/iangullo/mudclub/assets/87307767/31ef21e1-853b-4947-a91e-37f6d7cfaae3)

* Training Tasks can be edited and added - each task is linked to a Drill with a proposed duration and editable remarks.

![Team-train-task-edit](https://user-images.githubusercontent.com/87307767/230018088-e292d573-31a5-4d08-8f90-7cddf382d10d.png)

### Team (or Season) holiday
A holiday will only have a name. If it is created for the Club season and not for a specific team, it will be added to each team calendar.

## Drills
Repository of exercises searchable by title, kind or skills. Drills can be created by users that are also coaches.

![Drill-index](https://github.com/user-attachments/assets/6f8aff33-3475-4592-986d-d72e216e71d6)

### Drill: Edit
A Drill can be created by coaches or club managers. a drill can be created only by its author or a club manager.

![Drill-edit](https://github.com/user-attachments/assets/6d1c6040-2746-4552-8044-c25084a6ff46)

Apart from adding a description and defining the kind, space, targets and skills that the drill is designed to work on, drills can be broken down into multiple steps, each with optional text explanation and/or diagram.

### Drill: Diagrams
Diagrams can be loaded from image files - clicking on the image will ask the user to select a file to load from the client device filesystem:
<img width="681" height="743" alt="diagram load" src="https://github.com/user-attachments/assets/9840b7e1-e673-4a05-ad10-2636be6c2d64" />

Or created/modified with the in-built SVG editor that allows placing of objects,drawing arrows (passing, shooting, etc) and modifying colours or positions for each object.
<img width="567" height="598" alt="drill-diagram-editor" src="https://github.com/user-attachments/assets/24e49ad7-ef46-433b-a166-8c5f98eb4712" />

**Note: **This diagram editor is not yet really functional for touch interfaces

## Management
### Club definition
Edit Club logo, name, nick name, and contact details.

![Club-edit](https://github.com/user-attachments/assets/695bc4c7-9974-44e1-89f4-cac8ac2a9bb0)

### Users
MudClub users of our server - identified by an email, authenticated with a password and with a defined role (User, Coach, Manager, Secretary or Administrator).

![User-index](https://github.com/user-attachments/assets/27feb67a-27fe-44d0-87d1-4b769b3043bb)

![User-create](https://github.com/user-attachments/assets/f3c30f56-84b1-48e9-9a02-3cb9d47144a9)

### Sports
View & manage different aspects of sports installed in MudClub - only basketball supported today - to be considered in the application:

![Sport-show](https://github.com/user-attachments/assets/8e8f304e-8264-49d9-b626-ea5523b381ea)

* Rules: Applicable rulesets that can be associated to each category.

* Categories: Competitions for each team, defined by name, age group and sex.

![Category-index](https://github.com/iangullo/mudclub/assets/87307767/ac9e6912-c5b1-4633-b8ff-caa56dfd70df)

* Competitions: Define the different divisions (identified by a name) in which the club competes.

![Competitions-index](https://github.com/iangullo/mudclub/assets/87307767/97ef2046-ce80-48e3-b74b-bc471a34e3fc)

### Seasons
Manage Seasons in the server, including.

![Season-index](https://github.com/user-attachments/assets/b388df4d-307b-452d-bbca-c5c451fa3c37)

* Create/Edit a season with start and end dates.

![Season-edit](https://github.com/user-attachments/assets/03812527-064b-45a4-a1a4-0f6262428127)

* Manage the club teams for each season.

![Team-index](https://github.com/iangullo/mudclub/assets/87307767/b9ca89af-d53d-4407-ac96-51ef64cf5918)

* Training slots time table for a season.

![Season-slots](https://github.com/iangullo/mudclub/assets/87307767/d5a17032-95cc-4bda-8353-8555acb2b88d)
* Training slots are linked to a team and training court.

![Season-slot-edit](https://user-images.githubusercontent.com/87307767/230019434-4d151feb-5343-435b-9997-0e14d8ed4712.png)

### Players
Manage club players (including contact information for legal guardians).

![Player-show](https://github.com/iangullo/mudclub/assets/87307767/f3599921-a957-4d51-ae6a-af30f1881462)


### Coaches
Keep track of club coaches.

![Coach-show](https://user-images.githubusercontent.com/87307767/230118918-342d9610-54aa-4e32-8f25-1cf7e0501563.png)


### Locations
Keep track of game & training court locations.

![Location-index](https://user-images.githubusercontent.com/87307767/230021186-9d9ebbaf-0259-46ba-b738-4d2636284063.png)

![Location-edit](https://user-images.githubusercontent.com/87307767/230118736-b4966796-75d5-4f33-b74e-a1f32c7d8eed.png)

