# Java Quiz App

A simple command-line Java quiz application implemented in a single file `QuizApp.java`.

## What this is

This repository contains a small Java program (`QuizApp.java`) that runs a text-based quiz in the terminal. It's intended as a learning project or starter template for students practicing Java basics (I/O, control flow, arrays/lists).

## Requirements

- Java JDK 8 or newer installed and `java`/`javac` available on your PATH.
- A terminal (Command Prompt, PowerShell, or similar).

## Files

- `QuizApp.java` - main Java source file containing the quiz application.

## Build & Run (PowerShell / Command Prompt)

To compile and run the app from the project root:

```powershell
# Compile
javac "QuizApp.java"

# Run
java QuizApp
```

If you prefer a single-line run (compile then run):

```powershell
javac "QuizApp.java"; if ($?) { java QuizApp }
```

## Usage

Follow the on-screen prompts. The program will display questions and accept input from the keyboard. Enter the answer choice (e.g., `A`, `B`, `C`) or the full answer depending on how `QuizApp.java` is implemented.

## Notes

- If your `QuizApp.java` depends on external resources (data files), ensure they are present in the project root or update the source to use absolute/relative paths.
- To run in an IDE (IntelliJ, Eclipse): create a new Java project, add `QuizApp.java` to `src`, and run the `main` method.


