# Nord Software Center

**Unified software discovery, installation and management for NordOS.**

Nord Software Center is the graphical software-management
application being developed by Nord Software.

Its purpose is to present a coherent software catalog and
management experience regardless of the execution environment
or package technology used by an application.

Users should be able to discover, install, update and remove
software without manually managing its underlying runtime.

## Project origin

Nord Software Center was established on December 2, 2026,
from the complete main-branch history of
[Cutefish App Center](https://github.com/serjykalstryke/cutefish-app-center).

The initial source revision is:

    4c04ae436498c394226b8f33d227150342fe0747

Cutefish App Center remains a separate community project.

Its development and potential adoption by Cutefish are
independent of Nord Software Center.

The projects may continue to share useful open-source work
while their respective platform requirements evolve.

## Current foundation

The inherited application provides a native C++20 graphical
frontend and a Python-based software-management backend.

Existing provider support includes:

| Provider | Responsibility |
| --- | --- |
| Debian | Distribution packages and repositories |
| Flatpak | Applications and associated runtimes |
| Snap | Applications and supporting components |
| AppImage | Portable application discovery and import |

Existing functionality includes:

- Search and categorized application discovery.
- Unified catalog identities across supported sources.
- Source selection and preferences.
- Installed software inventory.
- Software update review.
- Background update checks.
- Update history and failure recovery.
- Local package and AppImage import.
- Application details and artwork.
- Explicit software-source management.

Provider capabilities differ. AppImage downloads and updates,
for example, are currently publisher-managed.

These capabilities describe the inherited implementation,
not a completed native NordOS package-management system.

## Target NordOS architecture

Nord Software Center will become the graphical frontend
for NordOS software distribution and management.

Its long-term responsibilities include:

- Discovery of native Nord applications.
- Discovery of applications targeting supported Nord Subsystems.
- Unified application installation and removal.
- Management of application dependency requirements.
- Presentation of available application updates.
- Integration with registered application identities.
- Review of software sources and publisher information.
- Clear presentation of installation and permission requirements.

Native package management, installation authority and system
update execution belong to the appropriate NordOS services.

Nord Software Center should consume their defined interfaces
rather than implement a separate privileged package-management
architecture inside the graphical frontend.

## Nord Subsystems

NordOS intends to manage foreign application environments
through dedicated, versioned Nord Subsystems.

These include:

- Nord Linux Subsystem.
- Nord Windows Subsystem.
- Nord Darwin Subsystem.

The eventual Software Center should present compatible software
without requiring users to manually assemble its execution
environment.

The subsystem integration and native package format remain
under development.

## Nord SoftGlass

Nord Software Center will adopt the shared Nord Toolkit and
SoftGlass design language.

The design should preserve the inherited application's useful
catalog, source-selection and management functionality while
aligning its interface with NordOS Human Interface Guidelines.

First-party Nord Software will favor discoverable graphical
controls over dependence on traditional application menu bars.

## Development status

This repository has only recently been separated from
Cutefish App Center.

Its current source retains:

- The CutefishToolkit CMake dependency.
- The cutefish-app-center executable and package identity.
- Existing Cutefish desktop and service identifiers.
- Inherited Debian packaging and provider integration.
- Existing Cutefish-oriented CI workflows.

These are transitional implementation details.

GitHub Actions have been disabled in this repository pending
review and migration of the inherited workflows.

Do not install an unmodified build alongside Cutefish App Center
on a production system: their current package and service
identities can conflict.

## Building and testing

The inherited implementation targets Debian 13 AMD64
and a compatible Cutefish development environment.

For detailed dependency setup, build instructions, provider
behavior and test procedures, see the preserved
[Cutefish App Center README](README.Cutefish.md).

Clone the Nord repository rather than the original project:

    git clone https://github.com/serjykalstryke/NordSoftwareCenter.git

Use an isolated environment for development and package
transaction testing.

The inherited build instructions describe the original
application and must not be interpreted as instructions
for an already migrated Nord-native release.

## Roadmap

1. Establish independent package and application identities.
2. Port the frontend to native Nord Toolkit.
3. Adapt the graphical interface to Nord SoftGlass.
4. Integrate NordOS application lifecycle and resource APIs.
5. Establish integration with native Nord package management.
6. Adapt foreign software providers to Nord Subsystems.
7. Replace inherited CI and distribution infrastructure.

Native Nord package formats, update contracts and subsystem
management mechanisms will be defined through the wider
NordOS architecture.

## Related projects

- [NordOS](https://github.com/serjykalstryke/NordOS)
- [Nord Toolkit](https://github.com/serjykalstryke/NordToolkit)
- [Nord Framework](https://github.com/serjykalstryke/NordFramework)
- [Nord Files](https://github.com/serjykalstryke/NordFiles)

## License and attribution

Nord Software Center retains the original project's
BSD-3-Clause licensing, development history and attribution.

Cutefish App Center is a separate project and is not being
renamed or replaced by this repository.
