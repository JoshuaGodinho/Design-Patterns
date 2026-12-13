# HomeHive

**Smart Home Automation System (Design Patterns in Java)**

A smart home controller in Java that uses **18 design patterns** to manage lights, thermostats, users, support and messaging, plus a catalog of standalone examples of each creational, structural and behavioral pattern.

## Business problem
Smart home platforms have to support many device brands, subscription tiers and features that keep changing. Without a solid architecture, every new device or feature risks breaking existing ones, and the codebase becomes expensive to maintain.

## The problem
Build a central controller that can:
- control and monitor devices across floors and rooms (lights, heating and cooling),
- limit concurrent logins by subscription level,
- remember device settings per room,
- route premium support requests to the right level,
- send messages to groups of contacts using simple natural-language commands,

while staying modular, testable and easy to extend.

## The solution
Each requirement is handled by the pattern that fits it best:
- **Creational:** Singleton (one system controller), Factory Method and Abstract Factory (brand-specific device families such as Philips), Builder, Prototype, Object Pool (session limits).
- **Structural:** Proxy (authentication and access by subscription), Composite (Floors > Rooms > Devices for batch actions), Decorator (premium features on top of the base user pool).
- **Behavioral:** Command (device actions), State (on and off behavior), Memento (save and restore room settings), Chain of Responsibility (AI > general > specialist support), Interpreter ("send [message] to [group]"), Observer (message notifications), Iterator (contact groups).

The `Creational Patterns/`, `Structural/` and `Behavioural/` folders hold a small, standalone example of each pattern. The full system is in `Smart Home Automation System/`.

## Impact
- New device brands and features plug in through factories and commands without changing existing code.
- Subscription tiers and premium support are added as layers (Proxy, Decorator, Chain of Responsibility) rather than scattered `if` checks.
- The pattern catalog doubles as a study and interview reference.

## Tech stack
Java, object-oriented design, GoF design patterns

## How to run
```bash
cd "Smart Home Automation System/src"
javac *.java
java Main
```
