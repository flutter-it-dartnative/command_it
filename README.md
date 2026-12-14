# command_it (DartNative)

Command pattern for **DartNative** - wraps sync/async functions as callable `Command` objects with automatic `isRunning`, `canRun`, `errors`, `results`, and progress state exposed as `ValueListenable`s.

## Installation

```bash
dn pub add command_it
```

For `CommandBuilder` and `CommandResult.toWidget()`, add `command_it_flutter` (or the `flutter_it` umbrella package):

```bash
dn pub add command_it_flutter
```

For full documentation, see [flutter-it.dev](https://flutter-it.dev/documentation/command_it/getting_started).
