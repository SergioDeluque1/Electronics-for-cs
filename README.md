# Electronics for Computer Science — Logisim Circuits

This repository contains the digital logic circuits and `.circ` files I created for an **Electronics for Computer Science** class.

The circuits were designed and tested using **Logisim 2.7.1**. The repository also includes the Logisim JAR so the circuits can be opened and tested without needing to install Logisim separately.

## Repository Structure

    .
    ├── circuits/
    │   ├── circuit1.circ
    │   ├── circuit2.circ
    │   └── ...
    ├── logisim-generic-2.7.1.jar
    └── README.md

## Requirements

- Java JDK
- `logisim-generic-2.7.1.jar`

Check that Java is installed:

    java -version
    javac -version

## Opening a Circuit

To open a `.circ` file with Logisim:

    java -jar logisim-generic-2.7.1.jar circuits/circuit1.circ

You can also launch Logisim without opening a specific circuit:

    java -jar logisim-generic-2.7.1.jar

Then open the desired `.circ` file through **File → Open**.

## Running a Circuit from the Terminal

Logisim can be run in command-line mode to test circuits.

For example:

    java -jar logisim-generic-2.7.1.jar -tty table circuits/circuit1.circ

To see the available command-line options:

    java -jar logisim-generic-2.7.1.jar --help

## Compiling `.circ` Files

`.circ` files are **Logisim circuit files**, not Java source files, so they cannot be compiled directly with `javac`.

For example, this will **not** work:

    javac circuit1.circ

Instead, Java is used to run the Logisim JAR, which loads and executes the circuit:

    java -jar logisim-generic-2.7.1.jar circuit1.circ

If you need to compile Java code that uses the Logisim JAR, add it to the classpath.

### Linux / macOS

    javac -cp logisim-generic-2.7.1.jar <Program>.java
    java -cp .:logisim-generic-2.7.1.jar <Program>

### Windows

    javac -cp logisim-generic-2.7.1.jar <Program>.java
    java -cp .;logisim-generic-2.7.1.jar <Program>

## Course Context

These files were created as part of my coursework for an **Electronics for Computer Science** class.

The repository is essentially a collection of the circuits I built throughout the course, including exercises and projects involving digital logic and computer electronics.

Some circuits may be specific to individual assignments or experiments, so this repository is primarily a record of my coursework and learning rather than a polished standalone electronics library.

## Logisim Version

The circuits in this repository were created using **Logisim 2.7.1**.

The included JAR:

    logisim-generic-2.7.1.jar

is provided so the circuits can be opened and tested using the same Logisim version used during development.

## Example

If a circuit is located at:

    circuits/my_circuit.circ

run:

    java -jar logisim-generic-2.7.1.jar circuits/my_circuit.circ

This launches Logisim and opens the circuit.

## Disclaimer

These files were created for educational purposes as part of a course. The circuits and organization may reflect the requirements of individual assignments and may not represent production-quality digital designs.

## License

If this repository contains coursework, consider adding a license appropriate for your use case.

If the Logisim JAR is redistributed with the repository, its original license and redistribution terms should also be respected.
