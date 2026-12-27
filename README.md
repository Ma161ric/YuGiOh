# Yu-Gi-Oh! in Scala

Two-player card game written in Scala 3. It started as the project for the Software Engineering course at HTWG Konstanz and was built by a team of two in 2023.

## What it does

- Two players draw, play and attack in turns
- Playable in the terminal (TUI) and in a graphical interface (Scala Swing), both at the same time
- Games can be saved and loaded as XML or JSON

## How it is built

- **MVC:** model, controller and views are separated, the views follow the controller through the Observer pattern
- **Dependency injection:** Google Guice wires the components behind interfaces (`Module.scala`)
- **Design patterns:** Command with an undo manager, Strategy, State
- **Tests:** 42 ScalaTest tests for the model and for saving and loading

```
src/main/scala/de/htwg/se/yuGiOh/
  aview/        terminal and graphical interface
  controller/   game flow, commands and strategies
  model/        field, player, cards, file IO
  util/         Observable, UndoManager
```

## Run it

You need a JDK and [sbt](https://www.scala-sbt.org/).

```bash
sbt run
sbt test
```

## Team

[Marcel](https://github.com/ma161ric) and [Sarah](https://github.com/sxrxhxmxsxrxs)

## License

[MIT](LICENSE)
