# Placeholders
We can specify placeholder delimiters while creating the `MessageHandler`. Default delimiters are `%` for start, and `%` for end (same characters)
```java
MessageHandler handler = MessageHandler.create(
    repository,
    wiring -> {
        // format is: "{{identifier_parameter}}"
        wiring.delimiting(
          "{{", // start
          "}}" // end
        );
    }
);
```