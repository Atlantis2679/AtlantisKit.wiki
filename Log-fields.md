The log fields are an abstraction over AdvantageKit to provide a way to interact more easily with the log.
Currently, AdvantageKit is usually used like this:
- define abstract IO class.
- Inside it, define inputs class using `@AutoLog` or manually defining `toLog()` and `fromLog()`.
- defining implementations for the IO class by overriding the `updateInputs(inputs)` method.
- using the IO and inputs class and call `io.updateInput(inputs)` and `Logger.processInputs(key, inputs)`.
- using the values of inputs (like `inputs.angle`) and methods of IO (like `io.setSpeed(1)`).
- record values by calling `the Logger.recordValue(key, value)`.

There are multiple disadvantages of this:
