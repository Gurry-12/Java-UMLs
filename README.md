# OOP Assignment - Inheritance & Polymorphism Systems

This repository contains five small Java applications demonstrating core object-oriented programming concepts:
inheritance, runtime polymorphism, encapsulation, constructor chaining, proper use of `this` and `super`, 
and safe data validation.

All systems follow a similar structure:
- Abstract base class with common attributes and abstract polymorphic method
- Two concrete subclasses with category-specific behavior
- Array-based storage of objects
- Interactive console menu for creating and displaying records
- Strict input validation via a shared `Helpers` utility class

## Systems Included

1. **Customer Account Management System**  
   Savings Account vs Current Account  
   Features: deposit, withdraw (with type-specific rules), balance protection

2. **Course Enrollment and Student Profile System**  
   Regular Student vs Scholarship Student  
   Features: different fee/scholarship handling, unified profile display

3. **Hospital Staff Record System**  
   Doctor vs Nurse  
   Features: specialization & practice years vs shift type, enum-based departments

4. **Product Inventory and Category System**  
   Electronics vs Clothing  
   Features: warranty/brand vs size/material (enums), price validation

5. **Vehicle Registration and Usage System**  
   Car vs Bike  
   Features: fuel type & color vs engine capacity (enums), usage charge

## Project Structure
src/
├── main/java/
│   ├── com.gurpreet.arrayobject.models/
│   │   ├── Account.java, SavingsAccount.java, CurrentAccount.java
│   │   ├── Student.java, RegularStudent.java, ScholarshipStudent.java
│   │   ├── Staff.java, Doctor.java, Nurse.java
│   │   ├── Product.java, Electronics.java, Clothing.java
│   │   ├── Vehicle.java, Car.java, Bike.java
│   │   └── enums (Department, Specialization, ShiftType, Sizes, Material, OilType, EngineType)
│   └── com.gurpreet.arrayobject.test/
│       ├── AccountTest.java
│       ├── StudentTest.java
│       ├── StaffTest.java
│       ├── ProductTest.java
│       └── VehicleTest.java
└── com.gurpreet.helpers/
└── Helpers.java
text## Features Demonstrated

- Inheritance & "is-a" relationships
- Abstract classes and methods
- Runtime polymorphism (array of base type → calling overridden methods)
- Encapsulation (private fields, getters only where needed, no unnecessary setters)
- Constructor chaining (`super()` calls)
- Input validation & prevention of invalid object states
- Enum usage for type-safe categorical data
- Interactive console menu (add records, display all, show count)

## How to Run

1. Clone the repository
2. Open the project in your preferred IDE (IntelliJ, Eclipse, VS Code)
3. Set the source root to `src/main/java`
4. Run any of the `*Test.java` classes (they contain `public static void main`)

Example:
```bash
java com.gurpreet.arrayobject.test.AccountTest
Requirements Met (per assignment)

Stores multiple objects in an array
Uses constructors with chaining (super)
Applies inheritance between base and specific types
Demonstrates runtime polymorphism
Protects data via encapsulation
Uses getters/setters only when logically required
Prevents invalid states (via constructor & method validation)
Uses this and super appropriately

Technologies

Java 8+ (no external libraries)
Console input/output only

Author
Gurpreet
Jaipur, Rajasthan