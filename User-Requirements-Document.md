Version | Description of change | Author | Date
--- | --- | --- | ---
0.1 | Initial version | [skiwi2](https://github.com/skiwi2) | 04 January 2015
0.2 | Added requirements to the graph shown in the Android app | [skiwi2](https://github.com/skiwi2) | 04 January 2015
0.3 | Rewrote UCR4.7 to indicate that HearthMonitor should not hook into the HearthStone process | [skiwi2](https://github.com/skiwi2) | 05 January 2015

In this document the User Requirements will be outlined, we will be using the MoSCoW representation, which has the following priority levels:
- **M**ust have
- **S**hould have
- **C**ould have
- **W**on't have

Now we will list the requirements per component.

## The log API
Identifier | Description | Priority
--- | --- | ---
UCR1.1 | The log API can be used in Java and in Android 4.0 and higher | Must have
UCR1.2 | The API entries can be serialized | Must have
UCR1.3 | The API has entries for combat, effect and game-state events | Must have
UCR1.4 | The API has entries for all data available in the logfile | Could have

## The log reader

Identifier | Description | Priority
--- | --- | ---
UCR2.1 | The log reader can read individual entries from a HearthStone log file and store them in an entry defined by the log API | Must have
UCR2.2 | The log reader can read new entries from a HearthStone log file while the HearthStone application is writing into it | Must have

## The Android app

Identifier | Description | Priority
--- | --- | ---
UCR3.1 | The app runs on Android 4.0 and higher | Must have
UCR3.2 | The app works on smartphones and tablets | Must have
UCR3.3 | The app has a portrait and landscape mode, and rotates automatically | Must have
UCR3.4 | The app enters a game overview screen when a game starts | Must have
UCR3.5 | The app enters a game end overview screen when a game ends | Must have
UCR3.6 | The game overview screen shows the name and class of both players | Must have
UCR3.7 | The game overview screen shows the current turn number | Must have
UCR3.8 | The game overview screen shows the life points of both players | Must have
UCR3.9 | The game overview screen shows if the player can do lethal damage that turn | Should have
UCR3.10 | The game end overview screen shows a graph with data of the game | Should have
UCR3.11 | The game overview screen has an option to show a graph with data of the game | Could have
UCR3.12 | The graph with data of the game has an option to show data for both players | Should have
UCR3.13 | The graph with data of the game has an option to show the following properties: Life points, Cards drawn, Cards in hand, Minions on field, Minions played, Spells played | Should have

## The HearthMonitor tool

Identifier | Description | Priority
--- | --- | ---
UCR4.1 | HearthMonitor runs on any Operating System supporting the full version of Java 8 | Must have
UCR4.2 | HearthMonitor can locate the HearthStone log file | Must have
UCR4.3 | HearthMonitor can show help information on how to enable HearthStone to write to the log file | Should have
UCR4.4 | HearthMonitor can read the live log file | Must have
UCR4.5 | HearthMonitor can read a saved log file | Should have
UCR4.6 | HearthMonitor communicates with the Android app and sends live log entries from the log API, in serialized format | Must have
UCR4.7 | HearthMonitor can directly hook in the HearthStone process | Won't have
