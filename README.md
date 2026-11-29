<p align="center"><img src=".github/icon.png" alt="UniversityStuff icon" width="120"></p>

# University Informatics Coursework

University informatics exercises and course projects collected by subject. The repository includes independent C++, C#, Java, SQL, TypeScript, and notebook-based work rather than one application.

## What’s inside

- `NumericalMethods(Golubeva)/` includes integration, interpolation, and Runge–Kutta exercises.
- `SystemProgramming/` and `Unix/` contain automata, parsing, and concurrency labs.
- `MasterMMAI/`, `DataAnalysis/`, and `ML/` contain additional coursework, including database and machine-learning projects.

## Build and run

There is no repository-wide build. Open the solution, notebook, or build file in the assignment folder. For example, with CMake 3.15+ and a C++14 compiler:

```sh
cmake -S "NumericalMethods(Golubeva)/Runge_Kutta" -B build-rk
cmake --build build-rk
```

Run the resulting `Runge_Kutta` executable from the build output.
