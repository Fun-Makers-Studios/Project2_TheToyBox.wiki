In this document all the technical specifications related with the project will be laid out. This project will be developed in C++.

## Purpose

The main purpose of our video game is to entertain people and for us, the developers, to learn.

## Background

This is a project asked to be made by the UPC for Project 2 subject. 

## Requirements

By now this is just a guess, it will be updated during the development.

<html>
<body>
<!--StartFragment-->

Hardware | Minimum Requirements
-- | --
Operating System | Windows XP/Vista/7
Processor | 1.2GHz processor
RAM | 512 MB
Graphics Card | DirectX 8-compatible graphics card with at least 32MB of video memory
Storage | 250 MB

<!--EndFragment-->
</body>
</html>

## Detailed design

### Software used

#### Code
* [Visual Studio 2019](https://visualstudio.microsoft.com/es/vs/older-downloads/)
* [Github Desktop](https://desktop.github.com)

#### External Libraries
* [SDL2](https://github.com/libsdl-org/SDL/releases/tag/release-2.26.4)
* [Pugi XML](https://pugixml.org)
* [Brofiler](https://github.com/bombomby/optick/releases)

#### Assets Creation/Editing
* [Adobe Photoshop 2023](https://www.adobe.com/es/products/photoshop.html) (Art)
* [Aseprite](https://www.aseprite.org/download/) (Art)
* [Ableton Live](https://www.ableton.com/en/trial/) (Music and Sound)

#### Profiling
* [Brofiler](https://www.optickprofiler.com)

#### Map Creation
* [Tiled](https://www.mapeditor.org/download.html)

### Code style

#### General Conventions

* Code will be written in C++, comments and commits will be written all in English.
* Use of Get/Set no synonyms
 
```c++
 //Use
 GetAttackRange();
 SetItem();
```

* Indentation:

```c++
if(isAlive)
{
   //Here do everything needed
}
```

#### Variables
* Usage of understandable and simple words:

```c++
 int health; //for single name variables
 int attackRange; //for compound name variables
```

#### Functions
* Funcitons will be named with PascalCase:

```c++
CreateEntity();
GetPosition();
```

#### Enumerators
* Enumerators will also be named in PascalCase.
* Enumerator variables will be namde with UpperCase and SnakeCase.

```c++
enum PlayerType {
  SOLDIER = 0;
  VEHICLE_TANK = 1;
};
```

#### Conditionals
* Avoid the use of operators:

```c++
if(isAlive)
{
   
}
//We will try to avoid
if(isAlive == true)
{

}
```

#### Comments
* Comments will be simple and understandable.
* Always trying to go directly to the point and give the best explanation possible in a few words.

#### Temporal variables
* We will be using i, j, k for the temporal variables inside of loops.

#### White spacing
* Separate variables that are not from the same data type:

```c++
int health;
int attackRange;

bool isAlive;
bool inCombat;
```

#### UML
* The UML will be added and updated once we start developing all the modules needed.

## Implementation plan

#### Feature List


## Performance Budgets

* The game will be able to run in 1920x1080 resolution at 60 fps or with Vertical Syncronization activated (frame rate variable depending on screen refresh rate in Hz).

* Sprites, textures, particles and images will use .png format.

* Sounds Effects will use .wav format and Background Music .ogg format at 44100 Hz.

* Data files will use .xml format.

## Tests

When adding a new thing into our program we test first if the program works. Then in the case that it does not work, we start debugging around the changes we made in the program, looking for the thing that is causing it.

Once is found, we try to fix it in the most efficient way following the [Detailed design](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/TDD-(Tech-Design-Document)#detailed-design) section and the [Runbook section](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/TDD-(Tech-Design-Document)#runbook) from this page.


***
[< Previous page >](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/GDD-(Game-Design-Document))  [< Next page >](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/Production-Plan)
