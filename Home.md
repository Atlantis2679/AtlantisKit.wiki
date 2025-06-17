# Welcome to the AtlantisLib wiki!
AtlantisLib is a set of tools for working with WPILib and specifically AdvantageKit. It simplifies the management of robot inputs, value tuning from the dashboard, network alerts, and more. AtlantisLib is designed to help teams boost development speed, improve efficiency in working with the robot, and easily incorporate advanced features, all while maintaining clean, organized code without unnecessary complexity.
This wiki contains documentation of AtlantisLib, as well as recommendations and tips on how to organize and write a robot code with WPILib, AdvantageKit, and AtlantisLib.

AtlantisLib currently has 4 primary parts:
- **[Log Fields](https://github.com/Atlantis2679/RobotBase/wiki/Log-Fields):** An abstraction over AdvantageKit that simplifies the definition of inputs and outputs, creating a cleaner and less error-prone API for IO management.
- **[Tunables](https://github.com/Atlantis2679/RobotBase/wiki/Tunables):** An extension of WPILib's `Sendable` system that enables interactive tuning and command execution from the dashboard, while remaining safe for replay. It also includes useful features like nesting and convenient construction of tunable commands using the command composition API.
- **[Network Alerts Manager](https://github.com/Atlantis2679/RobotBase/wiki/Network-Alerts):** A manager for WPILib's network alerts, making it easier to handle them with less code while keeping the system clean and efficient.
- **[Helpers](https://github.com/Atlantis2679/AtlantisLib/wiki/Helpers):** The helper classes are a collection of generic utilities designed to perform specific tasks, such as managing a rotational sensor.

> Note that AtlantisLib and this wiki assume familiarity with the basics of how WPILib robot projects are structured and how AdvantageKit handles logging and replay.

### Setup
To include AtlantisLib in your robot code, add the following to your vendordeps:

```https://atlantis2679.github.io/AtlantisLib/AtlantisLib.json```

Alternatively, download the .json manually and place it in your project's `vendordeps/` folder.

Note that you still have to set up AdvantageKit independently, as instructed in the [AdvantageKit documentation](https://docs.advantagekit.org/).

AtlantisLib is designed to be as minimal as possible in your code, requiring just one line to update each feature:
```java
LogFieldsTable.updateAllTables();
TunablesManager.update();
NetworkAlertsManager.update();
```
For each feature you want, add the corresponding line for it in the `robotPeriodic()` inside the `Robot.java` file, **IN THIS ORDER AND BEFORE ANYTHING ELSE**.
> Since Log Fields is used inside the Tunables, you will have to enable it too for Tunables to work. And again, make sure to update Log Fields **before** Tunables.

### Contact us:
Have a question, bug, or feature request? Feel free to [contact us](https://github.com/Atlantis2679/AtlantisLib/issues) — we’d like to hear from you!