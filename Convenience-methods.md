# Methods and some examples
There're many methods for ease the message handling in the `MessageHandler` interface.
### Obtaining messages
Methods for obtaining messages (not sending)

#### MessageHandler#get
```java
String message = messageHandler.get(entity, messagePath, /* optional, varargs */ jitEntities);
```
where `message` is the obtained message, `entity` is the used entity for placeholders and language specification (it can be an entity that will be resolved to another entity, see about [entity resolvers here](https://github.com/yusshu/nmessage/wiki/resolving), `messagePath` is the message location in a file, commonly separating by dots `.` for internal sections (depending on `NodeFile`) and `jitEntities` are the [Just-In-Time Entities](https://github.com/yusshu/nmessage/wiki/jit), used to replace placeholders only in that method call.

For example:
```java
MailList userMailList = mails.getRecentMails(user);
String message = messageHandler.get(user, "message.welcome", userMailList);
```
where `userMailList` is a Just-In-Time entity, and it will call a `PlaceholderProvider` registered for type `MailList` and identifier specified
in the message at `message.welcome` message

#### MessageHandler#replacing
```java
String message = messageHandler.replacing(entity, messagePath, /* var-args */ replacementPack);
```
Same as above, but replaces literal strings specified in code. Where `replacementPack` is a var-args array of `Object`. It's a pair array of `String` and `Object`. I mean, you must add a `String` and then an `Object`, and so on. Elements in even indexes are replaced by the elements in odd indexes in the message. It's util for just-in-time replacements that aren't necessary entities.

See this example in a 'command' using a command manager with parametric commands support

```java
// command: setmoney <money>
@Command(name = "setmoney")
void setMoney(@Sender User user, int money) {
    String message = messageHandler.replacing(
         user, "message.updated-money",
        "{{added}}", money,
        "{{total}}", user.getBalance() + money
    );
    // send the message
}
```

#### MessageHandler#formatting
```java
String message = messageHandler.formatting(entity, messagePath, /* varargs */ args);
```
Same as above, but the last parameter is the ordered argument array, used to format the message using `String#format(String, Object[])`

For example:
```java
String message = messageHandler.formatting(user, "message.welcome", user.getBalance(), user.getTopIndex()); 
```
Where `message.welcome` is `Hello {{player_name}}, you have %s coins and you are in the #%s order`
(using the `String#format` format `(%s, %d, etc...)`)

### Sending messages
Sending has a similar definition. They have the prefix `send` and then `formatting` or `replacing` but they accept a `Mode`