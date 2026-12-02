# Railway Reservation System

A simple console-based **Railway Reservation System** developed in C++.  
It allows users to book train tickets, cancel tickets, view ticket details, and display booked or cancelled tickets.

This project demonstrates core Object-Oriented Programming (OOP) concepts such as:

- Encapsulation
- Inheritance
- Polymorphism
- Class and object design
- Input validation

## Features

- Book a train ticket
- Select from available trains
- Choose Sleeper or AC coach
- Automatically generate a PNR number
- Cancel a ticket using PNR
- View complete ticket information
- Display all booked, cancelled, or all tickets
- Update available seat count after booking or cancellation
- Validate numeric input to prevent invalid input errors

## Technologies Used

- C++
- Standard Template Library (STL)
- Vectors
- Object-Oriented Programming

## How to Run

### Requirements

- C++ compiler such as GCC or MinGW

### Compile the Program

```bash
g++ railway_reservation_system.cpp -o railway
```

### Run the Program

```bash
./railway
```

On Windows, use:

```bash
railway.exe
```

## Available Trains

| Train Number | Train Name |
|---|---|
| 12302 | Howrah Rajdhani Express |
| 19269 | Muzaffarpur Express |
| 15566 | Vaishali Express |
| 12952 | Mumbai Express |
| 12562 | Swantantrata Senani |

Each train initially has 50 available seats.

## Ticket Categories

| Coach Type | Fare |
|---|---|
| Sleeper | Rs. 500 |
| AC | Rs. 1200 |

## Menu Options

1. Book Train Ticket  
2. Cancel Train Ticket  
3. View Ticket Information  
4. Display All Booked / Cancelled Tickets  
5. Exit  

## Project Structure

```text
railway-reservation-system/
│
├── railway_reservation_system.cpp
├── README.md
└── LICENSE
```

## OOP Concepts Used

### Encapsulation

Private data members are used in the `Ticket` class, such as PNR, train number, coach, fare, and cancellation status.

### Inheritance

The `Ticket` class inherits from the `Person` class.

```cpp
class Ticket : public Person {
```

### Polymorphism

The `show()` function is declared as virtual in the base class and overridden in the derived class.

```cpp
virtual void show();
void show() override;
```

## Sample Output

```text
====================================
     RAILWAY RESERVATION SYSTEM     
====================================
1. Book Train Ticket
2. Cancel Train Ticket
3. View Ticket Information
4. Display All Booked / Cancelled
5. Exit
------------------------------------
Enter your choice (1-5):
```

## Developed By

**SHAHAM SAJID**  
-JAMIA MILLIA ISLAMIA

## License

This project is created for educational purposes.
