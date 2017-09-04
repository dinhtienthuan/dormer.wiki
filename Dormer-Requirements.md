# Welcome to the Dormer requirements

## Overview
The Dormer is a web app that helps an administrator manages all rooms and students in a dormer.

### For managing rooms:
* View a list of rooms.
* View a specific room.
* Search room.
* Add a new room.
* Update a specific room.
* Lock/Unlock a specific room.
* Lock/Unlock a list of specific rooms.
* Assign a specific student to a specific room.
* Assign a list of specific students to a specific room.

### For managing students:
* View a list of students.
* View a specific student profile.
* Search student profiles.
* Add a new student profile.
* Update a specific student profile.
* Lock/Unlock a specific student.
* Lock/Unlock a list of specific students.
* Assign a specific student to a specific room.
* Assign a list of specific students to a specific room.

## Structure of room
* ID
* Room name
* Description
* Status
  - Lock
  - Unlock
* List of assigning students

## Structure of student profile
* ID
* First name
* Last name
* Date of birth
* Gender
* Status
  - Lock
  - Unlock
* Assigning room
