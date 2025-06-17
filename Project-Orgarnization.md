This is an example of how you might want to organize your project structure when using our library. It is not a must, but we find this organization to be easy to navigate and maintain, and it works well with separate IO classes
(read more about [IO separation](https://github.com/Atlantis2679/RobotBase/wiki/Log-Fields#separate-io-class)).
You can also refer to our [2025 season robot code](https://github.com/Atlantis2679/RobotCode2025).

# Project Structure
We put only the important things (e.g., Robot, RobotMap, RobotContainer, and so on) in the main directory.

Then we create a "subsystems" directory from the main one. Each subsystem gets its directory in that folder.

Inside each subsystem folder (for example, inside the "pivot" subsystem folder), there is the main subsystem file, a constants file that relates only to that specific subsystem, a commands file that defines basic commands for the subsystem, and an IO folder. It is separated so we won't accidentally use the protected IO methods from within the subsystem (read more in the [Log Fields Page](https://github.com/Atlantis2679/RobotBase/wiki/Log-Fields#separate-io-class)).

Inside the IO folder, we create an abstract IO class (for example, "PivotIO"), and all the other implementations of the IO, which inherit the generic IO (for example, "PivotIOSparkMax"). In the subsystem main file, we just create an instance of the generic IO class, for example:
```java
FunnelIO io = Robot.isReal() ? new FunnelIOSparksMax(this.fieldsTable) : new FunnelIOSim(this.fieldsTable);
```

We also create an `allcommand` folder in the main directory, in which the `allcommands.java` file will be placed. The `allcommands.java` contains complex commands that requires multipul subsytems, and only uses the commands provided by each indevidual subsystem to concatenate commands.