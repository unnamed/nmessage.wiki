# The MessageSender
Sends messages according to mode to a specific entity

### Definition
```java
public interface Messenger<E> {
  void send(E receiver, Mode mode, String message);
}
```
The method provides the `receiver` (the entity that must receive the given `message`), the `mode` (how to send the message, this will be explained later), and the sent `message`.

### Implementation
If no `modes` were provided while constructing the `MessageHandler`, the `mode` argument is always null.
Specifying modes:
```java
// create your Mode implementation enum
enum EnumMode implements Mode {
  INFO, WARN, SEVERE
}

// and then...
MessageHandler handler = MessageHandler.create(
    repository,
    wiring -> {
      wiring.withModes(EnumMode.class);
    }
);
```

Checking modes:
```java
public class UserMessenger implements Messenger<User> {
  @Override
  public void send(User receiver, Mode mode, String message) {
    // nMessage ensures type-safety here
    EnumMode enumMode = (EnumMode) mode;
    // you can also add "outputs" (ex. window message, console message, etc)
    switch (enumMode) {
      case INFO:
        receiver.send(message);
        break;
      case WARN:
        receiver.warn(message);
        break;
      case SEVERE:
        receiver.severe(message);
        break;
    }
  }
}
```

### Configuring
Set the `Messenger` for a specific type while constructing `MessageHandler`
```java
MessageHandler handler = MessageHandler.create(
    repository,
    wiring -> {
      // set the modes
      wiring.withModes(EnumModes.class);
      // set the messenger
      wiring.specify(User.class)
            .setMessenger(new UserMessenger())
            // it's a fluent API, you can also set the linguist here
            .setLinguist(new UserLinguist());
    }
);
```