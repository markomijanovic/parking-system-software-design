# Parking System Software Design

Complete software-design model for a multi-interface parking management system. The project focuses on system architecture, UML modeling and user-interface design rather than production implementation.

![System architecture](diagrams/system-architecture/ArhitekturaSistema.png)

## System scope

The design covers a central parking system connected to public and administrative web applications, vehicle entry and exit devices, and a payment terminal. It models the main flows for vehicle access, parking availability, ticketing, payments, subscriptions, pricing, inspection and reporting.

## Design artifacts

- System architecture and component relationships
- Use-case diagrams for public, administrative and operational actors
- Domain and class diagrams for parking, transactions, configuration and shared data types
- Sequence diagrams for vehicle entry, vehicle exit and payment
- State machines for parking spaces and tickets
- Collaboration and communication diagrams
- UI mockups for the public portal and administration workflows
- Editable StarUML source model

## Repository structure

```text
.
├── diagrams/
│   ├── class-diagrams/
│   ├── collaboration-diagrams/
│   ├── sequence-diagrams/
│   ├── state-machines/
│   ├── system-architecture/
│   ├── ui-mockups/
│   └── use-cases/
└── parking-system-model.mdj
```

The diagram filenames retain terminology from the original university assignment, while the folder structure is organized in English for easier navigation.

## Viewing and editing

- PNG files can be viewed directly on GitHub.
- Open `parking-system-model.mdj` with [StarUML](https://staruml.io/) to inspect or edit the complete model.

## Project context

This repository is a cleaned public portfolio edition of a university Software Design course project. Submission documents and personal academic identifiers are intentionally excluded.

## Academic integrity

Original academic project developed by Marko Mijanović. Reuse does not constitute authorship and must comply with applicable academic-integrity rules.

## License

Distributed under the MIT License. See `LICENSE` for details.
