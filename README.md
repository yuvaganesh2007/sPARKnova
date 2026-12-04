# sPARKnova – Parking Lot Management System

**sPARKnova** is a console-based Parking Lot Management System developed using **C++** as a team project by three members for the Object-Oriented Programming with C++ course.

The application simplifies parking lot operations by managing vehicle entry and exit, allocating parking spaces, calculating parking fees, and maintaining payment records. It provides separate interfaces for administrators and users, with support for different vehicle categories and their corresponding parking rates.

## Features

### 1. Vehicle and Parking Management
- Supports two vehicle categories: Cars and Bikes.
- Cars are categorized into 5-seater and 7-seater vehicles.
- Bikes are categorized into Scooty and Gear types.
- Automatically assigns the first available parking spot.
- Prevents duplicate entries for vehicles that are already parked.
- Displays occupied and available parking spaces.

### 2. Admin Management
- Password-protected administrator login.
- Check-in vehicles by entering vehicle details and check-in time.
- Check out vehicles and generate parking bills.
- View the current parking lot status.
- Access checkout and payment history.
- Password input is masked for privacy.

### 3. User Interface
- Allows users to retrieve their parking information using their vehicle registration number.
- Displays the assigned parking spot, check-in time, and vehicle details.

### 4. Parking Fee Calculation and Payments
The system calculates parking charges based on the vehicle category and total parking duration.

| Vehicle Category | Hourly Rate |
|---|---:|
| 5-Seater Car | ₹100 |
| 7-Seater Car | ₹120 |
| Scooty | ₹50 |
| Gear Bike | ₹70 |

- Calculates charges proportionally based on the actual parking duration, including minutes.
- Generates a checkout bill containing vehicle details, parking duration, hourly rate, and total amount.
- Supports completed and unsuccessful payment attempts.
- Maintains parking and payment records using file handling.

## Object-Oriented Programming Concepts

The project demonstrates several fundamental OOP concepts in C++:

- **Abstraction:** The `Vehicle` class is an abstract base class containing pure virtual functions.
- **Inheritance:** `Car` and `Bike` derive from the `Vehicle` class.
- **Runtime Polymorphism:** Virtual functions and base-class pointers enable vehicle-specific input, display, and hourly-rate calculations.
- **Encapsulation:** Classes such as `ParkingLot`, `ParkingSpot`, `Admin`, and `User` organize data and operations using access specifiers.
- **Function Overriding:** Derived vehicle classes implement their own versions of the virtual functions defined in `Vehicle`.
- **Constructors:** Explicit and parameterized constructors initialize objects and their dependencies.
- **Exception Handling:** Used to handle invalid user inputs, vehicle selections, and other input-validation scenarios.
- **Dynamic Memory Management:** `unique_ptr` manages vehicle objects and their ownership within parking spots.

## Technologies Used

- **Programming Language:** C++
- **Concepts:** Object-Oriented Programming, STL, Exception Handling, File Handling
- **Libraries:** Standard C++ Library, `<bits/stdc++.h>`, `<conio.h>`

## Project Structure

```text
sPARKnova/
│
├── include/
│   ├── ParkingLot.h
│   ├── ParkingSpot.h
│   ├── Vehicle.h
│   ├── admin.h
│   ├── user.h
│   └── parking_log.txt
│
├── src/
│   ├── main.cpp
│   ├── ParkingLot.cpp
│   ├── ParkingSpot.cpp
│   ├── Vehicle.cpp
│   ├── admin.cpp
│   └── user.cpp
│
├── .vscode/
│   └── tasks.json
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- A C++ compiler supporting C++14 or later.
- GCC/MinGW compiler.
- Windows environment (the project uses `<conio.h>` for masked password input).

### Compilation and Execution

Open a terminal in the project directory.

Navigate to the source directory:

```bash
cd src
```

Compile the project:

```bash
g++ -std=c++14 main.cpp ParkingLot.cpp ParkingSpot.cpp Vehicle.cpp admin.cpp user.cpp -o ../sPARKnova.exe
```

Run the application:

```bash
..\sPARKnova.exe
```

### Default Admin Credentials

The administrator credentials currently defined in `main.cpp` are:

- **Username:** Not required
- **Password:** `admin123`

## Future Improvements

Potential enhancements include:
- Implementing a graphical user interface for easier interaction.
- Introducing database integration for more robust and scalable record management.
- Adding support for additional vehicle categories and configurable parking rates.
- Improving authentication and payment integration.

## Contributors

Developed collaboratively by a team of **three members** as part of the Object-Oriented Programming with C++ course.

