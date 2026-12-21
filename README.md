# Cross Road Game — Java

Java desktop game coursework with source files, image assets and IDE project settings.

**Repository:** `cross-road-game-java`  
**Technology:** Java 8 (Eclipse classpath), desktop game code and image assets  
**Visibility:** Public  

**Project status:** Academic game project.

## Scope and learning outcomes

- Separate controller, entity, input, state, utility and view packages.
- Eclipse Java 8 project with a separate image-resource folder; useful for learning game state and rendering.

## Project workflow

Import Eclipse project → locate main entry → run game → inspect game state, input handling and rendering.

## Repository structure

- [`CrossRoadGame/src`](CrossRoadGame/src)
- [`CrossRoadGame/images`](CrossRoadGame/images)
- [`CrossRoadGame`](CrossRoadGame)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Open the `CrossRoadGame` project in the matching Java IDE, identify its main entry point and run with a compatible JDK.

### Import and run

1. Use an Eclipse-compatible Java 8 development environment. Import `CrossRoadGame` as an existing project; the `.classpath` declares `src/` and `images/` as source roots.
2. Locate the entry class in the source packages and run it as a Java application. Build from source; do not rely on checked-in `bin/` output.
3. Check the assets load correctly before modifying gameplay.

## Maintenance and limitations

Existing artwork may have separate rights. Do not redistribute assets without permission; exclude generated binaries from future commits.

## Verification checklist

Import with the Java 8 project configuration, verify resource folders are recognized, then test startup and movement/game state transitions. Do not reuse third-party artwork without rights.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
