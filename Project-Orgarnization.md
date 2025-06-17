# Suggested Project Structure

This is a suggested way to organize your project structure when using **AtlantisLib**. It’s not required, but we’ve found this structure to be easy to navigate and maintain—especially when using separate IO classes.  
Learn more about [IO separation](https://github.com/Atlantis2679/RobotBase/wiki/Log-Fields#separate-io-class).  
You can also check out our [2025 season robot code](https://github.com/Atlantis2679/RobotCode2025) for a real-world example.

---

## Root Directory

At the root of your robot project, keep only the most essential files:

- `Robot.java`
- `RobotMap.java`
- `RobotContainer.java`
-  Possibly global constants

This keeps the top level clean and focused on the robot’s overall flow.

---

## 🔧 Subsystems

Under the root, create a folder named `subsystems/`. Each subsystem should live in its own directory inside this folder. For example:
```
src/
└── main/
└── java/
└── frc/
└── robot/
├── Robot.java
├── RobotContainer.java
├── allcommands/
└── subsystems/
├── pivot/
├── funnel/
└── ...
```

### Each Subsystem Folder Should Contain:

- `Pivot.java` – The main subsystem class  
- `PivotConstants.java` – Constants specific to this subsystem only  
- `PivotCommands.java` – Basic commands for controlling the subsystem  
- `io/` – IO interface and implementations (explained below)

---

## IO Separation

Inside each subsystem folder, create an `io/` directory to separate IO logic from the rest of the code. This helps avoid accidentally calling hardware methods directly from the subsystem logic.

The `io/` folder should include:

- An abstract base class (e.g. `PivotIO.java`)
- One or more implementations (e.g. `PivotIOSparkMax.java`, `PivotIOSim.java`, etc.)

Then, in your subsystem constructor, instantiate the appropriate IO based on whether you're running on real hardware or simulation:

```java
PivotIO io = Robot.isReal()
    ? new PivotIOSparkMax(this.fieldsTable)
    : new PivotIOSim(this.fieldsTable);
```
This pattern makes hardware simulation much easier and safer.

## Multi-Subsystem Commands

In the root of your project, add a folder named allcommands/ with a file named AllCommands.java.

This file contains complex commands that coordinate multiple subsystems. These commands should only use the public commands provided by each individual subsystem—never direct IO or low-level logic. This keeps your multi-subsystem commands modular and reusable.