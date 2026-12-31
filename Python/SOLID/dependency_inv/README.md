# Dependency Inversion Principle (DIP)

A module should not depend on the implementation details of its dependencies:

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

## Example: Notification methods

### Before: Dependence on concrete classes

`Notification` creates and uses `Email` and `SMS` directly. Adding another notification type requires changing `Notification`.

```python
class Email:
    def send_email(self):
        print("Sending email")


class SMS:
    def send_sms(self):
        print("Sending SMS")


class Notification:
    def __init__(self):
        self.email = Email()
        self.sms = SMS()

    def sender(self):
        self.email.send_email()
        self.sms.send_sms()
```

### After: Depend on an abstraction

Python does not have a built-in `interface` keyword. An abstract base class can define the common contract that each notification method must implement.

```python
from abc import ABC, abstractmethod


class Message(ABC):
    @abstractmethod
    def send_message(self) -> None:
        pass


class Email(Message):
    def send_message(self) -> None:
        print("Sending email")


class SMS(Message):
    def send_message(self) -> None:
        print("Sending SMS")


class Notification:
    def __init__(self, messages: list[Message]):
        self.messages = messages

    def sender(self) -> None:
        for message in self.messages:
            message.send_message()


notification = Notification([Email(), SMS()])
notification.sender()
```

`Notification` now depends on the `Message` abstraction rather than on `Email` or `SMS`. To add another notification type, implement `Message` and pass an instance to `Notification`; the `Notification` class does not need to change.

Passing the message objects into `Notification` is called **dependency injection**.

