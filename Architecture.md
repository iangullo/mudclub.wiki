# MudClub software architecture

The code is structured as follows.

## Components
Several custom ViewComponents designed to minimise repetitive HTML coding in Views and Helpers:
* **AccordionComponent**: Used to create flowbite accordions for html views. Creation requires passing an :accordion Hash including an Array of :objects to display in accordion.
* **ButtonComponent**: manage regular buttons used in views receiving a :button hash. Different :kinds are implemented (add/remove, delete, back/forward, import/export, link, jump, etc.)
* **CalendarComponent**: calendar view as ViewComponent using TailwindCSS, it takes a start_date and, optionally a collection of events to render.
* **DropdownComponent**: Two-level Dropdown menus relying on custom javascript controller.
* **FieldsComponent**: The main workhorse to generate views in Mudclub. It renders fields: passed as array of table cell rows managing different kinds of content for each field (icon, label, text-box, button, etc.).
* **FlashComponent**: Display controller notifications.
* **GridComponent**: Sortable & filterable content grids.
* **ModalComponent**: Used to manage standardised modal views.
* **ModalPieComponent**: Display chartkick pie charts in modal views.
* **NestedComponent**: Unified way to manage nested-forms. relies on [stimulus-rail-nested-form](https://github.com/stimulus-components/stimulus-rails-nested-form) 
* **SearchComboComponent**: Search interface box capable of taking multiple search items. relies on custom search javascript controller.
* **SubmitComponent**: Cancel/Return and (optiona) submit/edit/save buttons to attach in any view.
* **TopbarComponent**: Unified application topbar - managed by ApplicationController

## Controllers
Perform all data preparation and actions - leverage Helper & Components to maximize "ruby" coding vs HTML or CSS.

## Models
Object management - including associations and custom information access.

## Helpers
Auxiliary code to define required Component definitions for each view.

## Views
Actual HTML views to be served - minimalistic files mostly just rendering Components already created by Controllers.