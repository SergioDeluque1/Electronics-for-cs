Electronics for Computer Science — Logisim Circuits

This repository contains the digital logic circuits and .circ files I created for an Electronics for Computer Science class.

The circuits were designed and tested using Logisim 2.7.1 and cover the various digital logic concepts and exercises completed throughout the course. The repository also includes the Logisim JAR so the circuits can be opened and tested without requiring a separate Logisim installation.

Repository Structure
.
├── circuits/
│   ├── circuit1.circ
│   ├── circuit2.circ
│   └── ...
├── logisim-generic-2.7.1.jar
└── README.md


The exact organization may vary depending on the exercise or assignment.

Requirements
Java JDK
logisim-generic-2.7.1.jar

Check that Java is installed:

java -version
javac -version

Opening the Circuits

To launch Logisim with a specific .circ file:

java -jar logisim-generic-2.7.1.jar circuits/circuit1.circ


Or launch Logisim without opening a specific circuit:

java -jar logisim-generic-2.7.1.jar


The circuit can then be opened through File → Open.

Running a Circuit from the Terminal

Logisim can also be used in command-line mode. For example:

java -jar logisim-generic-2.7.1.jar -tty table circuits/circuit1.circ


This is useful for testing circuits and viewing their inputs and outputs without using the graphical interface.

To see the available command-line options:

java -jar logisim-generic-2.7.1.jar --help

About Compiling .circ Files

.circ files are Logisim circuit files, not Java source files. They should not be compiled directly with javac.

For example, this will not work:

javac circuit1.circ


Instead, Java is used to run the Logisim JAR, which loads and executes the circuit:

java -jar logisim-generic-2.7.1.jar circuit1.circ


If Java code needs to interact with Logisim, the JAR can be added to the Java classpath:

Linux / macOS
javac -cp logisim-generic-2.7.1.jar MyProgram.java
java -cp .:logisim-generic-2.7.1.jar MyProgram

Windows
javac -cp logisim-generic-2.7.1.jar MyProgram.java
java -cp .;logisim-generic-2.7.1.jar MyProgram

Course Context

These files were created as part of my coursework for an Electronics for Computer Science class.

The repository serves as a collection of the circuits I built during the course, including exercises and projects involving digital logic and computer electronics concepts.

Some circuits may be experimental or specific to a particular assignment, so the repository should primarily be viewed as a record of my coursework and learning rather than a polished standalone electronics library.

Logisim Version

The circuits in this repository were made for Logisim 2.7.1.

The included:

logisim-generic-2.7.1.jar


is provided to make it easier to reproduce and test the circuits using the same Logisim version used to create them.

Running the Circuits

For a circuit located at:

circuits/my_circuit.circ


run:

java -jar logisim-generic-2.7.1.jar circuits/my_circuit.circ


That's it — Java launches Logisim and Logisim loads the .circ file.

Disclaimer

These files were created for educational purposes as part of a university/college course. The circuits and organization may reflect the requirements of individual assignments and may not represent production-quality digital designs.

License

If this repository contains coursework, consider adding a license appropriate for your use case. If the Logisim JAR is redistributed with the repository, its original license and redistribution terms should also be respected.
