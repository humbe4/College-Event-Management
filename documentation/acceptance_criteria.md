
# Acceptance Criteria – College Event Management System

## US-1: Student Registration

- Given a student is on the registration page,
  When the student enters valid details,
  Then the system should create a new student account.

- Given a student enters an already registered email,
  When the student submits the form,
  Then the system should display an error message.

## US-2: Student Login

- Given a registered student is on the login page,
  When the student enters valid credentials,
  Then the system should allow the student to log in.

- Given a student enters incorrect credentials,
  When the student submits the login form,
  Then the system should display an error message.

## US-3: View Upcoming Events

- Given a student is logged in,
  When the student opens the events page,
  Then the system should display all upcoming events.

- Given no upcoming events are available,
  When the student opens the events page,
  Then the system should display a suitable message.

## US-4: Event Registration

- Given a student is logged in and an event is available,
  When the student clicks the Register button,
  Then the system should save the event registration.

- Given a student has already registered for an event,
  When the student tries to register again,
  Then the system should prevent duplicate registration.

## US-5: Admin Adds Event

- Given an administrator is logged in,
  When the administrator enters valid event details,
  Then the system should save and display the new event.

- Given the administrator submits incomplete event details,
  When the administrator saves the event,
  Then the system should display validation messages.

## US-6: Admin Approves Student Registration

- Given an administrator is logged in,
  When the administrator approves a pending registration,
  Then the registration status should change to Approved.

- Given a registration is rejected by the administrator,
  When the administrator updates its status,
  Then the registration status should change to Rejected.

## US-7: Faculty Views Participation Reports

- Given a faculty coordinator is logged in,
  When the coordinator opens the reports page,
  Then the system should display event participation details.

- Given participation data is available,
  When the coordinator views the report,
  Then the system should display the relevant student and event information.