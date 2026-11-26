# Hospital Appointment Scheduler

A Java educational project for managing hospital appointments, healthcare professionals, diaries and shared medical resources. The application offers both a console interface and a Java Swing graphical interface.

## Features

- Healthcare professional and diary management
- Appointment scheduling and calendar views
- Shared resources such as operating theatres, MRI scanners and X-ray equipment
- Scheduler state history using the Memento pattern and a stack
- File-based saving and loading using Java serialization

## Getting started

Install a JDK (Java 8 or later; a recent JDK is recommended).

```bash
git clone https://github.com/Cjwanne/hospital-appointment-scheduler.git
cd hospital-appointment-scheduler
javac -d out *.java
java -cp out project.OperationScheduler
```

Choose `1` for the console interface or `2` for the Swing GUI. A graphical desktop is required for GUI mode.

## Architecture

| Component | Responsibility |
| --- | --- |
| OperationScheduler | Application entry point |
| Scheduler | Scheduling and shared resource management |
| SchedulerGUI / ConsoleUI | User interfaces |
| HealthProfessional / Diary | Professional records and diaries |
| Appointment / Task / TimeSlot | Scheduling domain models |
| Resource | Shared medical resources |
| UndoManager / SchedulerMemento | State history and restoration |
| FileManager | Persistence |

## Technical skills

Java, object-oriented programming, Swing, collections (maps, lists and stacks), the Memento design pattern, and file I/O.

## Verification

All 13 Java source files compiled successfully during repository preparation. Full interactive behaviour has not been tested.

## Attribution and licence

The original project is distributed under the MIT License, copyright (c) 2025 deen109365. See [LICENSE](LICENSE). Original source code and attribution are preserved. This repository is a portfolio copy of the original project; individual contributions are not specified here.

This is an educational prototype, not a production clinical scheduling system. Use fictional data only.
