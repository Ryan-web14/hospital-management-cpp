# Hospital Management System

A console-based hospital management system written in C++17, built around an object model of 21 classes covering patients, doctors, appointments, consultations, prescriptions, exams, hospitalisation and billing.

The project was designed UML-first: class and use-case diagrams were produced before implementation, and the code follows them.

![Class diagram](docs/diagramme-classes.png)

## Domain model

The `Hospital` class is the aggregate root. It owns the collections of every other entity and exposes the operations that act on them.

```
Hospital
  ├── Patient ──────── PatientRecord ──── MedicalRecord
  │     └── EmergencyContact
  ├── Doctor ───────── Specialty
  │     └── DoctorSchedule
  ├── Appointment ──── DoctorAppointment
  ├── Consultation
  ├── Prescription ─── Treatment
  ├── Exam
  │     ├── BiologicalExam
  │     └── XrayExam
  ├── Hospitalisation
  └── Billing

Support types: Date, Times, NumberGenerator
```

`Exam` is the one polymorphic branch: `BiologicalExam` and `XrayExam` derive from it, so exams of different kinds are handled through the same interface.

Ownership is expressed with `std::shared_ptr` throughout, and entities are stored in `std::vector` and `std::map` collections held by `Hospital`. Record identifiers are produced by `NumberGenerator`, which draws from a uniform distribution and keeps a `std::set` of issued values so an identifier is never reused.

## Interface

Navigation is handled by the `menu` namespace, which holds a single `Hospital` instance.

Two areas are implemented and usable: **Patients** and **Doctors**, each with create, list, search, update and delete. The remaining areas (consultations, appointments, treatments, prescriptions, exams, hospitalisation) exist in the domain model but have no menu behind them, and the main menu marks them as such.

## Build

```bash
cmake -S . -B build
cmake --build build
./build/hospital
```

Requires CMake 3.16 and a C++17 compiler. No external dependencies.

Without CMake, compile the sources directly:

```bash
g++ -std=c++17 -I Code/include Code/src/*.cpp -o hospital
```

## Project layout

```
Code/
  include/     class declarations (.hpp)
  src/         implementations (.cpp), entry point in main.cpp
docs/          design documents
```

`docs/` holds the implemented class diagram and its drawio source, the earlier conceptual data model, the use-case diagram, and a note on the service acronyms used in it.

## State of the project

This is an academic project, and some areas are unfinished:

- Only the Patient and Doctor menus are implemented. The other six areas are modelled but not driveable from the interface.
- Persistence is partial. Data lives in memory for the duration of a session rather than in a database or file store.
- There is no test suite.
- Input validation at the menu layer is minimal.
- `Consultation::setFollowUps` ignores its argument and does nothing.

## What the project covers

- Class design from UML through to implementation
- Inheritance and polymorphism (`Exam` and its subclasses)
- Smart pointers and ownership semantics in modern C++
- Composition and aggregation across a 21-class domain model
- Separation of the domain layer from the interface layer

## License

MIT. See `LICENSE`.
