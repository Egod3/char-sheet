char-sheet
*********************
Overview
********

View/Edit a DND 5e (2014) JSON Character Sheet.

Build and Run
***************

- To build the application run ``cargo build``::

  $ cargo build

- To execute the application run ``cargo run`` or ``./target/debug/char-sheet``::

  $ cargo run -- --json-file <path to json char sheet>
  $ ./target/debug/char-sheet -- --json-file <path to json char sheet>

Test
****

- To execute the tests run ``cargo test``.

Updating this file
******************

- Run ``restview README.rst`` to view this file in a browser.

Design
******************

The code is broken down into four sections:
  - main.rs - This is the main application entrypoint.  It instanciates the App, handles if the char sheet file fails to load and sets up and cleans up the terminal/backend with ratatui.
  - ui.rs - This is the UI layer that interfaces with the ratatui library and displays the content to the user.  It also manages the states like changing health or inspiration.
  - app.rs - The App class which contains the CharSheet struct which is the representation of the Character loaded from the json file and info about the app state like if help is shown or which UI element is selected.
  - classes.lib - The classes library is where the game logic lives and the parsing for the json file. Currently only the Barbarian and Sorcerer classes are implemented and not fully.

Screen Shots
******************

Barbarian:

.. image:: assets/screenshots/char-sheet-barb.png
   :alt: Screenshot of my app
   :width: 600px
   :align: center

Barbarian Help Menu:

.. image:: assets/screenshots/char-sheet-barb-help.png
   :alt: Screenshot of my app
   :width: 600px
   :align: center

Barbarian Alt Color Magenta:

.. image:: assets/screenshots/char-sheet-barb-alt-color-magenta.png
   :alt: Screenshot of my app
   :width: 600px
   :align: center
