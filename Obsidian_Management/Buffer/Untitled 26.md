---
tags:
aliases:
created: 2025-12-28 00:38:36
modified:
visit-later: true
parent:
uid:
---
# New Note
```
sequenceDiagram
actor Patient
participant App as PatientApp
participant Svc as SchedulingService
participant Sch as Schedule
participant Slot as TimeSlot
participant Appt as Appointment
participant Notif as NotificationService

Patient->>App: bookAppointment(slotId, reason)
App->>Svc: book(patientId, slotId, reason)
Svc->>Sch: getSlot(slotId)
Svc->>Slot: isAvailable()

alt slot available
  Svc->>Slot: reserve()
  Svc->>Appt: <<create>>(patient, doctor, slot, reason)
  Svc->>Appt: confirm()
  Svc->>Notif: sendConfirmation(patient, Appt)
else slot unavailable
  Svc-->>App: SlotUnavailable
end
```

```mermaid
sequenceDiagram
actor Patient
participant App as PatientApp
participant Svc as SchedulingService
participant Sch as Schedule
participant Slot as TimeSlot
participant Appt as Appointment
participant Notif as NotificationService

Patient->>App: bookAppointment(slotId, reason)
App->>Svc: book(patientId, slotId, reason)
Svc->>Sch: getSlot(slotId)
Svc->>Slot: isAvailable()

alt slot available
  Svc->>Slot: reserve()
  Svc->>Appt: <<create>>(patient, doctor, slot, reason)
  Svc->>Appt: confirm()
  Svc->>Notif: sendConfirmation(patient, Appt)
else slot unavailable
  Svc-->>App: SlotUnavailable
end

```


```plantuml
@startuml
skinparam classAttributeIconSize 0

' ==== Boundary / Controller / Entities ====
class PatientApp <<boundary>> {
  +searchAvailability(specialty: String, date: Date): List<TimeSlot>
  +bookAppointment(slotId: String, reason: String): Appointment
}

class SchedulingService <<control>> {
  +findAvailableSlots(specialty: String, date: Date): List<TimeSlot>
  +book(patientId: String, slotId: String, reason: String): Appointment
  +cancel(appointmentId: String)
}

class Clinic {
  -name: String
}

class Patient {
  -patientId: String
  -fullName: String
}

class Doctor {
  -doctorId: String
  -fullName: String
  -specialty: String
}

class Schedule {
  +getSlot(slotId: String): TimeSlot
  +getAvailableSlots(date: Date): List<TimeSlot>
}

class TimeSlot {
  -slotId: String
  -start: DateTime
  -end: DateTime
  -status: SlotStatus
  +isAvailable(): Boolean
  +reserve()
  +release()
}

enum SlotStatus {
  AVAILABLE
  RESERVED
  BOOKED
}

class Appointment {
  -appointmentId: String
  -reason: String
  -status: AppointmentStatus
  -createdAt: DateTime
  +confirm()
  +cancel()
}

enum AppointmentStatus {
  CONFIRMED
  CANCELLED
}

class NotificationService {
  +sendConfirmation(patient: Patient, appt: Appointment)
  +sendCancellation(patient: Patient, appt: Appointment)
}

' ==== Relationships ====
Clinic "1" o-- "0..*" Doctor
Clinic "1" o-- "0..*" Patient

Doctor "1" *-- "1" Schedule
Schedule "1" *-- "0..*" TimeSlot

Appointment "1" --> "1" Patient
Appointment "1" --> "1" Doctor
Appointment "1" --> "1" TimeSlot

SchedulingService ..> Clinic
SchedulingService ..> NotificationService
PatientApp ..> SchedulingService

@enduml

```
___






```mermaid
classDiagram
class Member {
  +memberId: String
  +name: String
}

class Book {
  +isbn: String
  +title: String
}

class Copy {
  +copyId: String
  +status: CopyStatus
  +isAvailable(): bool
  +markLoaned(): void
  +markAvailable(): void
}

class Loan {
  +loanId: String
  +loanDate: Date
  +dueDate: Date
  +close(): void
}

class LibrarySystem {
  +borrow(memberId: String, isbn: String): Loan
  +findAvailableCopy(isbn: String): Copy
  +createLoan(memberId: String, copyId: String): Loan
  +returnCopy(copyId: String): void
}

class CopyStatus {
<<enumeration>>
AVAILABLE
LOANED
}

Member "1" --> "0..*" Loan : "has loans"
Loan "1" --> "1" Copy : "is for"
Book "1" --> "0..*" Copy : "has copies"

LibrarySystem ..> Member : "identifies member"
LibrarySystem ..> Book : "looks up book"
LibrarySystem ..> Copy : "selects available copy"
LibrarySystem ..> Loan : "creates/records loan"

```




___


```mermaid
classDiagram
direction LR

class Member {
  +memberId: String
  +name: String
}

class Book {
  +isbn: String
  +title: String
}

class Copy {
  +copyId: String
  +status: CopyStatus
  +isAvailable(): bool
  +markLoaned(): void
  +markAvailable(): void
}

class Loan {
  +loanId: String
  +loanDate: Date
  +dueDate: Date
  +close(): void
}

class LibrarySystem {
  +borrow(memberId: String, isbn: String): Loan
  +findAvailableCopy(isbn: String): Copy
  +createLoan(memberId: String, copyId: String): Loan
  +returnCopy(copyId: String): void
}

class CopyStatus {
<<enumeration>>
AVAILABLE
LOANED
}

Member "1" --> "0..*" Loan : has loans
Loan "1" --> "1" Copy : is for
Book "1" --> "0..*" Copy : has copies

LibrarySystem ..> Member : identifies member
LibrarySystem ..> Book : looks up book
LibrarySystem ..> Copy : selects available copy
LibrarySystem ..> Loan : creates/records loan

```