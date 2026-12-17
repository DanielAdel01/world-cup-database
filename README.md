# World Cup Database

A PostgreSQL database project completed as part of the freeCodeCamp Relational Database Certification.

## Project Description

This project stores and analyzes FIFA World Cup match data from 2014 and 2018.

The database contains information about teams and games, allowing SQL queries to retrieve statistics about match results, goals, tournament rounds, and champions.

## Database Structure

The database consists of two tables:

### 1. Teams
Stores the participating teams.

- `team_id`: Primary key
- `name`: Team name (unique)

### 2. Games
Stores World Cup match information.

- `game_id`: Primary key
- `year`: World Cup year
- `round`: Tournament round
- `winner_id`: Foreign key referencing the winning team
- `opponent_id`: Foreign key referencing the opposing team
- `winner_goals`: Goals scored by the winner
- `opponent_goals`: Goals scored by the opponent

## Project Files

| File | Description |
|---|---|
| `worldcup.sql` | Database dump containing the database structure and data |
| `insert_data.sh` | Bash script that imports teams and games from `games.csv` |
| `queries.sh` | Bash script containing SQL queries for analyzing World Cup data |

## Technologies Used

- PostgreSQL
- SQL
- Bash scripting
- Linux command line

## Key Features

- Relational database design
- Primary keys and foreign key constraints
- Data insertion using Bash scripts
- SQL aggregate functions (`SUM`, `AVG`, `MAX`, `COUNT`)
- Filtering and sorting data
- Table joins and subqueries
- World Cup statistics analysis

## Database Statistics

- **24 teams**
- **32 games**
- **2 World Cup tournaments:** 2014 and 2018

## Author

Daniel Adel

Completed as part of the [freeCodeCamp Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).

