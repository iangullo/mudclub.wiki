# Welcome to the MudClub wiki!

We will try to explain here how the overall architecture and features.

## Interface
* **MudClub Topbar:** Offers responsive application topbar menus.
* **Mudclub sections:** Views for each part of the application. Relying heavily on custom ViewComponents - especially FieldsComponent.


## Architecture
* **Components:** Several custom ViewComponents designed to minimise repetitive HTML coding in Views and Helpers
* **Controllers:** Perform all data preparation and actions - leverage Helper & Components to maximize "ruby" coding vs HTML or CSS.
* **Models:** Object management - including associations and custom information access.
* **Helpers:** Auxiliary code to define required Component definitions for each Controller.
* **Views:** HTML views to be served - minimalistic files mostly just rendering Components already created by Controllers.
* **Database:** Expecting an available PostgreSQL database server with a configured user access capable to create databases.Default configuration expects this user to be named _mudclub_ identified with password: _EtClausi_ (long story).

## Configuration
Key files to edit to deploy your own server.
* **assets/images:** All application icons are stored here. Feel free to edit/modify them with your own versions - e.g. 'clublogo.png' is used only to establish the html favicon.* **database.yml**: database type, connection and access credentials.
* **config**: Configuration files that you should consider editing before deploying your own server
  * **secrets.yml**: strongly advise to edit this to create your own secret key .
  * **storage.yml**: where you will be storing your data files - local storage by default.
  * **locales**: locale translation files - English and Spanish available for the moment. If you wish to contribute with new locales, feel free to reach out to me!
  * **initializers/locale & initializers/phonelib**: feel free to adapt to your own preference.

