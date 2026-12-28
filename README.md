# OpenMind
OpenMind is a desktop flashcard application for creating, organizing, and studying with flashcards.

It is built with Java 27 and uses JavaFX 27 GUI interface.

## Project Status
JFlash is currently under active development.

The first release is in progress, and additional features are being planned for future releases.

## Preview

|Light Mode|Dark Mode|
|:---:|:---:|
|![JFlash Application Preview](resources/images/JFlash-Light-Mode.png) | ![JFlash Application Preview](resources/images/JFlash-Dark-Mode.png)|

## Features
Here is a curated list of all of the available and planned features included within this application:

### Current Features

The application is currently under development. This section will be updated as features become available.

### Planned Features

#### Flashcard Creation and Editing
- Create, edit, duplicate, and delete flashcards
- Support multiple card formats, including:
  - Question-and-answer
  - Multiple choice
  - Fill-in-the-blank
  - Code-snippet review
- Support text, images, and other content on card fronts and backs
- Provide code-friendly formatting, including multi-line code, mono-spaced text, syntax highlighting, and a language label
- Support mathematical notation and diagrams, such as Mermaid diagrams
- Allow cards to be tagged or marker for later review

#### Deck Organization
- Organize cards into decks, which act as intractable folders
- Create, rename, move, and delete decks
- Add optional descriptions or categories to decks
- Search, sort, and filter decks and cards

#### Studying and Review
- Study a single deck or combine multiple decks
- Choose cards to review, such as missed cards, marked cards, or cards due for review
- Shuffle cards or study them in their deck order
- Use spaced repetition to schedule reviews based on how well a learner knows each card
- Let learners rate their recall after reviewing a card, so the review schedule can adapt
- Optionally include a session summary showing cards reviewed and progress

#### Progress Tracking
- Track study activity and card-level progress
- Show useful summaries, such as cards learned, cards due for review, and recent study sessions
- Allow learners to reset progress for a deck or individual card

#### Saving and Sharing
- Save decks locally so they can be used offline
- Import and export decks as JSON for backup or transfer between installations
- Validate imported files and provide clear feedback when a file cannot be imported
- Cloud storage may be considered as a future option

#### Application Experience
- Offer light and dark themes, adjustable font sizes, and customizable study layouts
- Provide keyboard shortcuts for common actions
- Support undo or confirmation for destructive actions where practical
- Design for accessibility, including keyboard navigation, visible focus indicators, readable contrast, and screen-reader-friendly controls

## Technologies

- Java 27
- JavaFX 27
- ControlsFX (adds extra JavaFX controls)
- SQLite (offline-first app local storage)

## Requirements

- Java 27 or newer

## Installation

Installation instructions will be added when a release is available.

I plan to use the JDK's `jpackage` tool to create a Linux release in Debian for Ubuntu-based distributions.

## Running the Application

Run instructions will be added when the project’s build and distribution process is finalized.

## Known Limitations

Known limitations will be documented here as they are identified.

## Contributing

Contribution guidelines will be added in the future. For now, feel free to open an issue to report a bug or suggest a feature.

## Acknowledgements

- [JavaFX](https://openjfx.io/) library and community behind the development for the graphical user interface framework
- The [Java](https://www.java.com/) community for useful libraries and documentation
- My [Twitch](https://www.twitch.tv/) community that watched me learn Java and stayed for the development of this project!

## License

OpenMind's own source code is licensed under the GNU General Public License v3.0. See the [`LICENSE`](LICENSE) file for the full license text.

OpenMind also uses JavaFX and may use other third-party components. Those components are governed by their own licenses and notices; see the relevant project files and dependency documentation for details. OpenJFX licensing information should not be reduced to a blanket statement that it is “GPL or commercial,” since the applicable terms depend on the component and distribution. <citation src="1,3"></citation>
