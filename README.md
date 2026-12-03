# Parking Slot and Fee Management System

## Project Description
The **Parking Slot and Fee Management System** is a Java-based desktop application built using Object-Oriented Programming (OOP) principles and Java Swing. It streamlines slot monitoring, vehicle check-in, flat-rate billing, and checkout operations for a 30-slot parking facility divided into dedicated Motorcycle (`#101–#115`) and Car (`#201–#215`) zones.

Parking attendants can assign vehicles either automatically by vehicle type or directly by clicking any slot on an interactive color-coded map, while recording plate numbers and intended parking durations. Each parked vehicle receives a unique Transaction ID (`TXN-XXXX`) and a timestamped Entry Parking Ticket, and the system automatically persists all active slot states and cumulative shift earnings to local JSON files (`parking_data.json` and `revenue_data.json`).

### *The project aims to replace error-prone manual logbooks with an organized, automated parking management and billing workflow.*

---

## Problem Being Addressed
Manual parking lot tracking using paper logbooks or unlinked spreadsheets often creates operational bottlenecks:
* **Slot Misallocation:** Attendants lose real-time visibility over open vs. occupied slots, causing entrance delays and congestion.
* **Duplicate or Lost Records:** Vehicles logged manually without validation can be double-booked, and paper records risk being lost between shifts.
* **Manual Billing & Ticket Errors:** Hand-writing tickets and calculating fees slows down entry and exit lanes.

---

## Project Objectives
* To provide real-time slot monitoring across 30 spaces (15 Motorcycle slots and 15 Car slots) via an interactive visual dashboard.
* To enforce standardized flat-rate pricing (**Php 15.00** for motorcycles and **Php 25.00** for cars) per entry.
* To prevent duplicate active plate numbers and enable instant vehicle lookup by plate number.
* To generate formatted, timestamped Entry Parking Tickets and Official Exit Receipts with unique Transaction IDs.
* To guarantee persistent data storage using local JSON files so records survive after closing the application.

---

## Target Users
* **Parking Attendants & Cashiers:** Staff who check vehicles in, assign open slots, locate parked vehicles, process checkouts, and issue official receipts.
* **Facility Supervisors & Administrators:** Managers who monitor real-time occupancy, total vehicles served, and cumulative shift revenue.

---

## Main Features
* **Interactive 30-Slot Visual Parking Map:** Color-coded grid displaying green buttons for `OPEN` slots and red buttons for `OCCUPIED` slots (labeled with the vehicle's plate number), supporting one-click check-in and checkout.
* **Live Dashboard & Revenue Summary:** Displays real-time availability counts per vehicle type alongside total shift earnings and total vehicles served.
* **Auto-Assign & Direct Slot Check-In:** Automatically assigns the next available slot for a selected vehicle type or lets the attendant click a specific open slot on the map.
* **Duplicate Plate Prevention & Plate Search:** Blocks duplicate active plate numbers and allows instant lookup of any parked vehicle's slot location, entry timestamp, and fee due.
* **Flexible Checkout (By Slot or Plate):** Releases occupied slots by either slot number or plate number, resets slot status to `AVAILABLE`, and updates shift revenue.
* **Automatic JSON Persistence:** Saves slot states and revenue totals to `parking_data.json` and `revenue_data.json` after every transaction and reloads them on startup.

---

## Technologies Used
* **Language:** Java (JDK 8 or higher)
* **GUI Framework:** Java Swing & AWT (`javax.swing`, `java.awt`)
* **Date & Time API:** `java.time.LocalDateTime` & `java.time.format.DateTimeFormatter`
* **Data Persistence:** Custom JSON serialization (`java.io.FileWriter`, `java.nio.file.Files`)
* **Development Tools:** Visual Studio Code / IntelliJ IDEA / Terminal (`javac`)

---

## Team Members and Roles
*(Replace the placeholders below with your actual group details)*

| Name | Role | Responsibilities |
| :--- | :--- | :--- |
| **[Member 1 Name]** | Project Lead & Backend Developer | Designed `ParkingSlot`, `MotorcycleSlot`, `CarSlot`, and core OOP architecture |
| **[Member 2 Name]** | Frontend / GUI Developer | Built the Java Swing interface (`ParkingGUI.java`) and interactive slot grid |
| **[Member 3 Name]** | Storage & Logic Developer | Implemented `ParkingLot.java` search/checkout logic and `JsonStorage.java` persistence |
| **[Member 4 Name]** | QA Tester & Documentation | Tested edge cases, input validation, and prepared `README.md` |

---

## Object-Oriented Programming (OOP) Concepts Applied
The code excerpts below are taken from the project's modular Java classes and formatted for readability.

### Encapsulation
**Where:** `ParkingSlot.java`, `VehicleType.java`, and `SlotStatus.java`

**Encapsulation** protects object attributes by declaring them `private` so external classes cannot modify them directly. Getter methods provide controlled read access, state updates are restricted to validated methods like `parkVehicle()`, and `enum` restricts vehicle types and statuses to valid constants.

```java
public enum VehicleType { MOTORCYCLE, CAR }
public enum SlotStatus { AVAILABLE, OCCUPIED }

public abstract class ParkingSlot {
    private int slotNumber;
    private VehicleType allowedVehicleType;
    private SlotStatus status;
    private String plateNumber;

    public int getSlotNumber() { return slotNumber; }
    public SlotStatus getStatus() { return status; }
    public String getPlateNumber() { return plateNumber; }

    public String parkVehicle(String plateNumber, int hours, String txnId) {
        if (status != SlotStatus.AVAILABLE) {
            return "Slot #" + slotNumber + " is already occupied.";
        }
        this.status = SlotStatus.OCCUPIED;
        this.plateNumber = plateNumber.toUpperCase().trim();
        this.hoursParked = hours;
        this.transactionId = txnId;
        return formatTicket("ENTRY PARKING TICKET", this.entryTime, calculateFee());
    }
}
```
The `ParkingSlot` class protects its data by declaring fields as `private` and ensuring slots can only be occupied through validated state transitions.

---

### Abstraction
**Where:** `ParkingSlot.java` and `JsonStorage.java`

**Abstraction** hides complex implementation details—such as receipt string formatting, timestamp generation, and JSON file serialization—behind clean, high-level method calls while defining an `abstract` blueprint for all parking slots.

```java
public abstract class ParkingSlot {
    public abstract double calculateFee();

    private String formatTicket(String title, String timestamp, double amount) {
        // Internal receipt formatting hidden from the GUI layer
        return String.format("| Transaction ID : %-23s | ...", transactionId);
    }
}
```
The `ParkingGUI` class simply calls `parkingLot.parkVehicle(...)` without needing to know how receipts are formatted or how data is written to `.json` files.

---

### Inheritance
**Where:** `MotorcycleSlot.java` and `CarSlot.java`

**Inheritance** allows specialized slot classes to reuse all fields, getters, ticket generation, and state-resetting logic from `ParkingSlot` using the `extends` keyword and `super()` constructor chaining.

```java
public class MotorcycleSlot extends ParkingSlot {
    private static final double FLAT_RATE = 15.00;

    public MotorcycleSlot(int slotNumber) {
        super(slotNumber, VehicleType.MOTORCYCLE);
    }
}
```
Both `MotorcycleSlot` and `CarSlot` inherit all core slot behaviors from `ParkingSlot` without duplicating code.

---

### Polymorphism
**Where:** `MotorcycleSlot.java`, `CarSlot.java`, and `ParkingLot.java`

**Polymorphism** allows `calculateFee()` to behave differently depending on the vehicle type. Both subclasses `@Override` `calculateFee()` with their respective flat rates, while `ParkingLot` manages all 30 slots inside a single `ParkingSlot[]` array at runtime.

```java
// MotorcycleSlot.java
@Override
public double calculateFee() {
    return 15.00;
}

// CarSlot.java
@Override
public double calculateFee() {
    return 25.00;
}
```
When `s.calculateFee()` is called during check-in, search, or checkout, Java dynamically executes the Php 15.00 or Php 25.00 rate based on the underlying subclass object.

---

### Exception Handling
**Where:** `JsonStorage.java` and `Main.java`

**Exception Handling** (`try-catch` blocks) ensures the application recovers gracefully from file read/write errors, corrupted JSON data, or system UI initialization failures without crashing during runtime.

```java
// JsonStorage.java
try (FileWriter writer = new FileWriter(SLOTS_FILE)) {
    writer.write(json.toString());
} catch (IOException e) {
    System.out.println("Error saving parking slots: " + e.getMessage());
}
```
If `parking_data.json` or `revenue_data.json` is missing, unreadable, or corrupted, `JsonStorage` catches the exception and safely falls back to default values instead of terminating the program.

---

## Instructions for Running the Program
1. **Prerequisites:** Ensure Java Development Kit (JDK 8 or later) is installed (`java -version`).
2. **Project Setup:** Place all 9 `.java` files inside a single folder named `ParkingManagementSystem`:
   * `VehicleType.java`
   * `SlotStatus.java`
   * `ParkingSlot.java`
   * `MotorcycleSlot.java`
   * `CarSlot.java`
   * `JsonStorage.java`
   * `ParkingLot.java`
   * `ParkingGUI.java`
   * `Main.java`
3. **Compile the Source Files:** Open a terminal inside the folder and run:
   ```bash
   javac *.java
   ```
4. **Run the Application:**
   ```bash
   java Main
   ```
   *(Note: `parking_data.json` and `revenue_data.json` are generated automatically in the project folder upon first launch.)*

---

## Sample Screenshots
*(Save screenshots of your running GUI inside a `screenshots/` folder and update the paths below)*

### 1. Main Dashboard & 30-Slot Visual Parking Map
![Main Dashboard](screenshots/dashboard.png)

### 2. Vehicle Check-In & Entry Parking Ticket
![Entry Ticket](screenshots/entry_ticket.png)

### 3. Vehicle Checkout & Official Exit Receipt
![Exit Receipt](screenshots/exit_receipt.png)

---

## Known Limitations
* **Fixed Slot Capacity:** Hardcoded to 30 total spaces (15 Motorcycle slots and 15 Car slots) without dynamic slot creation in the UI.
* **Flat-Rate Billing Only:** Charges a fixed fee per entry (Php 15.00 for motorcycles, Php 25.00 for cars) without automated overtime penalties.
* **Local Single-Terminal Storage:** Uses local `.json` files without multi-terminal network sync or user login authentication.

---

## Future Improvements
* **Overtime & Hourly Billing Rules:** Calculate overtime surcharges automatically based on elapsed time between entry and exit timestamps.
* **Admin Panel & Role Authentication:** Add password-protected settings to customize slot counts, rates, and shift report resets.
* **CSV / PDF Report Export:** Allow supervisors to export daily transaction logs for accounting.
* **Database Upgrade:** Migrate JSON storage to SQLite or MySQL for multi-gate parking facilities.

---

## Project Contributors
* **[Member 1 Manalo, Ivan Niño C.]** — [@itsmeivann](https://github.com/itsmeivann)
* **[Member 2 David, Christian Anjo A.]** — [@christiandavidstek](https://github.com/christiananjodavidstek)
* **[Member 3 Facundo, Jhapz Whinzel M.]** — [@Jhapz1223](https://github.com/Jhapz1223)
* **[Member 4 Jareño, Yilmaz Petrus O]** — [@25-00984-ghub](https://github.com/25-00984-ghub)
