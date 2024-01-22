# MudClub Interface
MudCLub offers a responsive user interface to access the different features.

## Topbar: General menus
Offer Quick access to general navigation usign buttons & dropdowns. Tailored to the user profile.

![Topbar-full](https://github.com/iangullo/mudclub/assets/87307767/d18f9c64-ca0b-41ae-afb6-ff583c283539)


![Topbar-mini](https://github.com/iangullo/mudclub/assets/87307767/a55af89f-a949-4b5a-a1b4-256966699338)
7c21a9de.png)

## Teams
Access the user's teams for this season or all teams for a specific season. Teams can be created and deleted only by an administrator. They can be managed by their coaches or an administrator.

![Team-show](https://github.com/iangullo/mudclub/assets/87307767/9d95cd9b-2d2a-44e8-902e-47be6fa72de9)

### Team: Roster
View or edit players that form part of a team.

### Team: Targets
View or edit a team's targets.

![Team-Targets](https://github.com/iangullo/mudclub/assets/87307767/e44f3f85-33ff-417a-a0d9-1c6558d5e969)

### Team: Plan
View or edit a team training plan per month.

![Team-plan](https://github.com/iangullo/mudclub/assets/87307767/4fd4fefa-fce1-43ef-8da3-e65ebc7e788d)

### Team: Training slots
View training slots assigned to a team (days, times and locations).

### Team: Edit
Change team name, category, division, home-court, applicable rules (conceived for basketball) and coaches.

![Team-edit](https://github.com/iangullo/mudclub/assets/87307767/2c502572-944c-4da7-9bc3-18db55259e4b)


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

![Team-train-edit](https://user-images.githubusercontent.com/87307767/230017731-97666e9c-f3ac-4f0a-84d4-7cfe46f51b0a.png)

* Training Tasks can be edited and added - each task is linked to a Drill with a proposed duration and editable remarks.

![Team-train-task-edit](https://user-images.githubusercontent.com/87307767/230018088-e292d573-31a5-4d08-8f90-7cddf382d10d.png)

### Team (or Season) holiday
A holiday will only have a name. If it is created for the Club season and not for a specific team, it will be added to each team calendar.

## Drills
Repository of exercises searchable by title, kind or skills. Drills can be created by users that are also coaches.

![Drill-index](https://user-images.githubusercontent.com/87307767/230117970-aaee6960-57e0-43b8-8570-053f9f684469.png)

A Drill can be edited only by its creator - or an administrator.

![Drill-edit](https://user-images.githubusercontent.com/87307767/230118171-b9bd2bf3-0b25-4994-b6ec-9f747660e3dd.png)

## Management
### Club name & logo

![Club-name-logo](https://user-images.githubusercontent.com/87307767/230119061-4b35a789-e18e-486f-8e3e-a7e7401b6923.png)

### Users
MudClub users of our server - idenfied by an email, authenticated with a password and with a defined role (User, Coach, or Admministrator).

![User-index](https://user-images.githubusercontent.com/87307767/230118268-b8bfb150-2406-47f8-b4a1-0209bfd237bd.png)

![User-edit](https://user-images.githubusercontent.com/87307767/230118310-61a2b7e8-2df2-46a4-8f2d-5a21ef8a8bee.png)

### Sports
View & manage different aspects of sports installed in MudClub - only basketball supported today - to be considered in the application:

![Sport-show](https://github.com/iangullo/mudclub/assets/87307767/19011466-a515-44cc-9de9-8bbb9eaccec1)

* Rules: Applicable rulesets that can be associated to each category.

![Sport-rules](https://github.com/iangullo/mudclub/assets/87307767/043e3b73-1051-4931-9439-1cfb86eaaece)

* Categories: Competitions for each team, defined by name, age group and sex.

![Category-index](https://github.com/iangullo/mudclub/assets/87307767/ac9e6912-c5b1-4633-b8ff-caa56dfd70df)

* Competitions: Define the different divisions (identified by a name) in which the club competes.

![Competitions-index](https://github.com/iangullo/mudclub/assets/87307767/97ef2046-ce80-48e3-b74b-bc471a34e3fc)

### Seasons
Manage Club Seasons, including.

![Season-index](https://user-images.githubusercontent.com/87307767/230118506-451d590e-e7f6-4c28-8403-f4fd676ea767.png)

* Create/Edit a season with start and end dates.

![Season-edit](https://user-images.githubusercontent.com/87307767/230019356-94e465ac-82c7-4d32-a8a8-16e239525ecf.png)

* Define the club teams for each season.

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

