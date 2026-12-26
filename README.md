# Settlement System (C++)

> A console simulation of a settlement that spends resources on buildings and produces goods over time.

Written in plain C++ without a game engine to show object-oriented design. The demo starts a city with wood and stone, constructs buildings and simulates ten days.

## Features

- Resources: wood, stone, gold, food and weaponry
- Buildings with a cost, a production interval and an output
- Major and minor settlement types sharing one base class
- Notifications through an interface, so the output method can be replaced
- Automatic memory management with `std::unique_ptr`

| Building | Cost | Produces | Every |
| --- | --- | --- | --- |
| Farmhouse | 50 wood | 20 food | 2 days |
| Blacksmith I | 80 wood, 40 stone | 5 weaponry | 4 days |

## Files

- `main.cpp` - ten-day demo
- `Settlement.h` - base class
- `MajorSettlement.h`, `MinorSettlement.h` - settlement types
- `Building.h`, `Buildings.h` - building base class and the two buildings
- `Resource.h`, `ResourceManager.h` - resource types and storage
- `Notification.h` - notification interface and console output
- `SettlementSystem.exe` - ready-built Windows program

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Settlement-System-CPP.git
cd Settlement-System-CPP
```

```bash
g++ -std=c++17 main.cpp -o SettlementSystem
./SettlementSystem
```

## Adding a building

Create a class in `Buildings.h` that inherits from `Building`, and set its `Name`, `Interval`, `Cost` and `Production`.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
