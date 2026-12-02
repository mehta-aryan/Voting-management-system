# Voting Management System

A console-based voting application in C++, which I built for my C++ course in my 1st year of college. It manages candidates, records votes and saves data between runs.

## Features

- **Admin panel:** password-protected menu to add or delete candidates, view results and reset the system
- **Voting:** each voter ID can vote only once
- **Results:** candidates ranked by votes, with total count and tie detection
- **File management:** candidates and voter records are saved to files and reloaded on startup
- **Console interface:** colored menus, formatted tables and input validation

## Concepts Applied

- **Object-oriented programming:** a `VotingSystem` class that encapsulates the data, with a constructor to load it and a destructor to save it
- **File handling:** reading and writing records with `ifstream` and `ofstream`
- **STL:** `vector`, `find`, and `sort` with a lambda
- **Parsing and error handling:** `stringstream`, `try` and `catch`

## Getting Started

You need a compiler with C++14 or later (GCC, Clang or MSVC).

```bash
git clone https://github.com/mehta-aryan/Voting-management-system
cd Voting-management-system
g++ -std=c++17 -o main main.cpp
./main
```

On Windows, run `main.exe`. In Visual Studio, create a C++ console project, add `main.cpp` and build.

## Usage

The main menu offers **Admin Login**, **Voter Login** and **Exit**.

- **Admin:** log in with the password `admin123`.
- **Voter:** enter a voter ID (without spaces), then choose a candidate by number. The admin must add candidates first.

## Project Structure

| File | Purpose |
|---|---|
| `main.cpp` | Application source code |
| `candidates.txt` | Candidate records, as `Name\|Party\|Votes` |
| `voters.txt` | IDs of voters who have voted |
| `LICENSE` | MIT License |

## License

This project is licensed under the [MIT License](LICENSE).
