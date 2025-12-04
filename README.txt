================================================================================
                    MUSEUM HEIST ADVENTURE GAME
                    Java Text-Based Adventure with GUI
================================================================================

PROJECT OVERVIEW
----------------
This is a Java-based text adventure game with a Swing GUI implementation. 
The game follows a museum heist theme where players must steal artifacts, 
avoid guards, and escape the museum. The project demonstrates Object-Oriented 
Programming principles, MVC design pattern, and various Java concepts.

================================================================================
                            HOW TO RUN THE GAME
================================================================================

CONSOLE VERSION (Text-Based):
-----------------------------
1. Compile all Java files:
   javac -d . *.java annotations\*.java gui\*.java util\*.java

2. Run the MVC console version:
   java ZorkMVCFixed

GUI VERSION (Swing):
--------------------
1. Compile all Java files:
   javac -d . *.java annotations\*.java gui\*.java util\*.java

2. Run the GUI launcher:
   java ZorkSwingLauncher

Or. Run oOProject.jar

Note: The GUI version requires the background_music.wav file in the sounds/ 
directory. The audio will play automatically when the game starts.

================================================================================
                              GAME FEATURES
================================================================================

GAMEPLAY:
---------
- Explore a 10-room museum exhibition maze
- Steal 3 valuable artifacts (Scarab, Jewel, Manuscript)
- Avoid or hide from patrolling guards
- Unlock doors using key cards
- Turn-based gameplay with guard movement
- Win by collecting all artifacts and escaping through the basement

ROOMS:
------
- Basement (starting location)
- Reception Area
- Hallway
- Multiple Exhibition Rooms (North, South, East, West, Center, etc.)
- Vault Gallery (secret room with final artifact)
- Toilets (hiding spots)

ITEMS:
------
- Artifacts: Scarab, Jewel, Manuscript
- Key Cards: Basement Key, Vault Key
- Doors: Locked doors requiring keys
- Terminals: Hackable security systems

GUARDS:
-------
- Multiple guards patrol different areas
- Guards move after each player turn
- Getting caught results in game over
- Random catch dialogue when caught

STEALTH MECHANICS:
------------------
- Hide in specific rooms (toilets, some exhibition rooms)
- Guards cannot catch you while hidden
- Use "hide" and "unhide" commands

================================================================================
                              GAME COMMANDS
================================================================================

MOVEMENT:
---------
go [direction]     - Move in a direction (north, south, east, west)
                    Example: "go north"

INVENTORY:
----------
take [item]        - Pick up an item from the current room
                    Example: "take scarab"
drop [item]        - Drop an item from your inventory
                    Example: "drop key"
inventory          - Display your current inventory

STEALTH:
--------
hide               - Hide in rooms with hiding spots
unhide             - Come out of hiding

PUZZLES:
--------
unlock [direction] - Unlock a door in the specified direction
                    Example: "unlock east"
                    Requires: Appropriate key card in inventory

INFORMATION:
------------
look               - Look around the current room
map                - Display the museum layout
guards             - Show guard positions and patrol routes
help               - Display all available commands

GAME CONTROL:
-------------
finished           - End your turn (allows guards to move)
save               - Save the current game state
load               - Load a previously saved game
quit               - Exit the game

================================================================================
                          PROJECT ARCHITECTURE
================================================================================

MVC DESIGN PATTERN:
-------------------
The project follows the Model-View-Controller (MVC) architecture:

MODEL (GameModelMVC):
- Manages all game data (player, rooms, guards, items)
- Contains business logic (movement, item handling, win conditions)
- Located in: ZorkMVCFixed.java (inner class)

VIEW (IGameView interface):
- GameViewSwing: Swing GUI implementation
- GameViewMVC: Console text-based implementation
- Displays game state and receives user input

CONTROLLER (GameControllerMVC):
- Coordinates between Model and View
- Processes user commands
- Updates view after model changes
- Located in: ZorkMVCFixed.java (inner class)

MAIN FILES:
-----------
ZorkMVCFixed.java      - MVC architecture implementation (console)
ZorkSwingLauncher.java - Main entry point for GUI version
GameViewSwing.java     - Swing GUI view implementation
CreateMap.java         - Game world initialization
Player.java            - Player character class
Guard.java             - Guard NPC class
RoomClasses.java       - All room type definitions
ItemClasses.java       - All item type definitions
Parser.java            - Command parsing logic
CommandType.java       - Enum of all valid commands

SUPPORTING CLASSES:
-------------------
Room.java              - Base room class
Character.java         - Base character class
GameObject.java        - Base item class
GameState.java         - Game state management
Exit.java              - Room connections
GameSaveData.java      - Save/load data structure
GameSaveManager.java   - Save/load functionality
GameContainer.java     - Generic collection utility

INTERFACES:
-----------
IGameView              - View interface for MVC pattern
Lockable               - Interface for lockable objects (doors)
Usable                 - Interface for usable items (terminals)
Hackable               - Interface for hackable objects (terminals)
Hideable               - Interface for hiding spots (rooms)

================================================================================
                        OBJECT-ORIENTED CONCEPTS
================================================================================

INHERITANCE:
------------
- Room classes extend abstract Room class
- Item classes extend abstract GameObject class
- Player and Guard extend Character class
- Inner classes for specialized room/item types

POLYMORPHISM:
-------------
- Interface implementations (Lockable, Hideable, Usable)
- Method overriding in subclasses
- Generic GameContainer<T> for type-safe collections

ENCAPSULATION:
--------------
- Private fields with public getters/setters
- Protected access for inheritance
- Package-private classes where appropriate

COLLECTIONS:
------------
- ArrayList: Player inventory, room items, guard patrol routes
- HashMap: Room connections, guard positions, command mappings
- GameContainer<T>: Generic type-safe container for game objects

GENERICS:
---------
- GameContainer<T extends Serializable>: Generic container class
- Type-safe collection management
- Used for player inventory and room item lists

ANNOTATIONS:
------------
- @Command: Metadata for game commands
- @GameConfig: Configuration metadata
- @Validated: Validation rules
- @SerializableGameObject: Serialization metadata

EXCEPTION HANDLING:
-------------------
- Try-catch blocks for file I/O operations
- Error handling for invalid commands
- Graceful handling of missing files/resources
- Input validation

SERIALIZATION:
--------------
- Serializable interface implementation
- Save/load game state functionality
- Preserves player position, inventory, guard states, door locks

MULTITHREADING:
---------------
- AudioManager uses separate thread for background music
- Non-blocking audio playback
- Daemon threads for background tasks

================================================================================
                         TECHNICAL REQUIREMENTS
================================================================================

JAVA VERSION:
-------------
- Java 8 or higher recommended
- Tested with Java 21

DEPENDENCIES:
-------------
- Standard Java libraries only
- javax.swing for GUI
- javax.sound.sampled for audio
- No external libraries required

FILE STRUCTURE:
--------------
JavaZork/
  ├── *.java                    (Main game classes)
  ├── annotations/              (Custom annotation definitions)
  │   ├── Command.java
  │   ├── GameConfig.java
  │   ├── SerializableGameObject.java
  │   └── Validated.java
  ├── gui/                      (Swing GUI components)
  │   ├── CommandInputPanel.java
  │   ├── GameOutputPanel.java
  │   ├── InventoryPanel.java
  │   ├── RoomInfoPanel.java
  │   └── StatusBarPanel.java
  ├── util/                     (Utility classes)
  │   └── GameContainer.java
  ├── sounds/                   (Audio resources)
  │   └── background_music.wav
  └── README.txt               (This file)

================================================================================
                        ASSIGNMENT REQUIREMENTS
================================================================================

REQUIREMENTS FULFILLED:
-----------------------
✓ Object-Oriented Programming
  - Classes and objects (Player, Guard, Room, GameObject)
  - Inheritance (Room subclasses, Character hierarchy)
  - Interfaces (IGameView, Lockable, Usable, Hackable, Hideable)
  - Polymorphism (interface implementations, method overriding)

✓ MVC Design Pattern
  - Model: GameModelMVC (data and business logic)
  - View: IGameView implementations (Swing and console)
  - Controller: GameControllerMVC (coordination)

✓ Collections Framework
  - ArrayList for dynamic lists
  - HashMap for key-value mappings
  - Custom GameContainer<T> generic collection

✓ Enums
  - CommandType enum for all game commands
  - GameStatus enum for game state

✓ Exception Handling
  - Comprehensive try-catch blocks
  - File I/O error handling
  - Input validation

✓ Generics
  - GameContainer<T extends Serializable>
  - Type-safe collections

✓ Input Parsing
  - Parser class for command tokenization
  - String manipulation and validation

✓ Serialization
  - Serializable interface
  - Save/load game state
  - Complex object serialization

✓ Annotations
  - Custom annotations (@Command, @GameConfig, @Validated)
  - Metadata for commands and configuration

✓ GUI Implementation
  - Java Swing GUI (GameViewSwing)
  - Multiple panels for different game aspects
  - Event-driven architecture

✓ Multithreading
  - Background music in separate thread
  - AudioManager with thread management


================================================================================
                              GAME OBJECTIVES
================================================================================

WIN CONDITION:
--------------
1. Collect all 3 artifacts:
   - Ancient Scarab
   - Golden Jewel
   - Ancient Manuscript

2. Find the basement key

3. Unlock the exit door in the basement

4. Escape through the door

5. Complete all steps without getting caught by guards

LOSING CONDITION:
-----------------
- Getting caught by a guard while not hidden

================================================================================
                            TIPS AND STRATEGY
================================================================================

1. Use the "map" command frequently to understand the layout
2. Check "guards" command to see guard positions before moving
3. Hide in toilets or exhibition rooms when guards are nearby
4. Collect artifacts as you explore
5. Remember to use "finished" to end your turn and let guards move
6. Save your game frequently using "save" command




