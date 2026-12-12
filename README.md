# DLSU Campus Pathfinder

A console program that loads a map of the DLSU manila campus from a text file and finds the path with the fewest stops between two buildings using Breadth-First Search (BFS).

## Requirements

- **JDK 25 or newer.** The program uses `IO.println` / `IO.readln` and an instance `void main()`, which are only available in Java 25+.

Check your version with:

```
java -version
```

## Files

```
ArrayQueue.java
Graph.java
GraphNode.java
Main.java
MapManager.java
Locations.txt
```

## Locations.txt format

Place `Locations.txt` in the same folder you run the program from. Each line is one connection between two places, separated by a space. Use underscores for names with spaces. The map holds up to 10 unique locations.

```
St._La_Salle_Hall Enrique_Yuchengo_Hall
St._La_Salle_Hall St._Joseph_Hall
St._La_Salle_Hall Henry_Sy_Sr._Hall
Enrique_Yuchengo_Hall Velasco_Hall
Enrique_Yuchengo_Hall Gokongwei_Hall
St._Joseph_Hall St._Miguel_Hall
St._Joseph_Hall St._Mutien_Marie_Hall
Henry_Sy_Sr._Hall Br._Andrew_Gonzalez_Hall
Henry_Sy_Sr._Hall Enrique_Razon_Sports_Center
Velasco_Hall St._Miguel_Hall
Velasco_Hall Gokongwei_Hall
St._Miguel_Hall St._Mutien_Marie_Hall
St._Mutien_Marie_Hall Enrique_Razon_Sports_Center
Gokongwei_Hall Br._Andrew_Gonzalez_Hall
Enrique_Razon_Sports_Center Br._Andrew_Gonzalez_Hall
```

## Compile

From the folder containing the files:

```
javac *.java
```

## Run

```
java Main
```

## Using the program

| Option | What it does |
|--------|--------------|
| 1 | Load `Locations.txt` and show the adjacency matrix |
| 2 | Show all locations sorted A-Z |
| 3 | Enter a start and destination to find the shortest path |
| 4 | Exit |

Load the map using option 1 before using option 3.

## What each student contributed
| Student| Contributions |
|--------|--------------|
| Cobreros | Build Graph method & Print Graph method |
| Cordova | Build BFS method % Sort and linear search algorithms |
| Molinyawe | Array Queue class & Read Map file
