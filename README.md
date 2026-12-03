# Leave Management System

A Python application to manage employee leave requests, with a console version and a Tkinter GUI version. Data is saved in JSON files.

## Files

| File | Purpose |
|---|---|
| `leave_management.py` | Business logic and console menus |
| `leave_management_gui.py` | Tkinter GUI (needs `leave_management.py` in the same folder) |
| `test_leave_management.py` | Unit tests |
| `data/` | JSON files, created automatically on first run |

## How to run

```bash
python leave_management.py          # console version
python leave_management_gui.py      # GUI version
python -m unittest -v               # run the tests
```

## Flowcharts

### 1. Overall program flow

```mermaid
flowchart TD
    A([Start]) --> B["Load employees, requests and balances from JSON files"]
    B --> C{"Main menu"}
    C -->|1| D["Employee Management<br/>Add, View, Search, Update, Delete"]
    C -->|2| E["Leave Management<br/>Submit, View, History, Approve,<br/>Reject, Cancel, Balance, Delete"]
    C -->|3| F["Reports<br/>Pending, Approved, Rejected, History,<br/>Balance, Department summary"]
    C -->|0| G([Exit])
    D --> H{"Rule broken?"}
    E --> H
    F --> H
    H -->|Yes| I["Show error message"]
    H -->|No| J["Perform action and save to files"]
    I --> C
    J --> C
```

### 2. Submit leave request

```mermaid
flowchart TD
    A([Submit leave request]) --> B{"Employee exists?"}
    B -->|No| X["Error: employee does not exist"]
    B -->|Yes| C{"Leave type valid?<br/>Casual, Sick, Earned"}
    C -->|No| X2["Error: invalid leave type"]
    C -->|Yes| D{"Dates valid and<br/>start date not after end date?"}
    D -->|No| X3["Error: invalid dates"]
    D -->|Yes| E["Calculate number of days"]
    E --> F{"Reason entered?"}
    F -->|No| X4["Error: reason cannot be empty"]
    F -->|Yes| G{"Days within available balance?"}
    G -->|No| X5["Error: insufficient balance"]
    G -->|Yes| H{"Overlaps with a Pending or<br/>Approved request?"}
    H -->|Yes| X6["Error: overlapping request"]
    H -->|No| I["Create request with next ID, status Pending"]
    I --> J["Save to file"]
    J --> K([Request submitted])
```

### 3. Approve, reject, cancel

```mermaid
flowchart TD
    A([Choose action and enter Request ID]) --> B{"Request exists?"}
    B -->|No| X["Error: request does not exist"]
    B -->|Yes| C{"Status is Pending?"}
    C -->|No| X2["Error: only pending requests allowed"]
    C -->|Yes| D{"Which action?"}
    D -->|Approve| E{"Balance still enough?"}
    E -->|No| X3["Error: insufficient balance"]
    E -->|Yes| F["Deduct days from balance<br/>Status = Approved"]
    D -->|Reject| G["Status = Rejected<br/>Balance unchanged"]
    D -->|Cancel| H["Status = Cancelled<br/>Balance unchanged"]
    F --> I["Save to file"]
    G --> I
    H --> I
    I --> J([Done])
```

### 4. Request status life cycle

```mermaid
stateDiagram-v2
    [*] --> Pending : Submit request
    Pending --> Approved : Approve (balance deducted)
    Pending --> Rejected : Reject
    Pending --> Cancelled : Cancel
    Approved --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

### 5. Delete record

```mermaid
flowchart TD
    A([Delete]) --> B{"What to delete?"}
    B -->|Leave request| C{"Request exists?"}
    C -->|No| X["Error: request does not exist"]
    C -->|Yes| D{"Confirm y/n"}
    D -->|n| Z["Cancelled, nothing deleted"]
    D -->|y| E{"Status is Approved?"}
    E -->|Yes| F["Return approved days to balance"]
    E -->|No| G["Balance unchanged"]
    F --> H["Remove request and save"]
    G --> H
    B -->|Employee| I{"Employee exists?"}
    I -->|No| X2["Error: employee does not exist"]
    I -->|Yes| J{"Has Pending requests?"}
    J -->|Yes| X3["Error: resolve pending requests first"]
    J -->|No| K{"Confirm y/n"}
    K -->|n| Z
    K -->|y| L["Remove employee, balances and requests, then save"]
```

## Business rules

- Employee must exist before applying for leave.
- Start date cannot be after end date, and the number of days is calculated automatically.
- Leave cannot exceed the available balance for that leave type.
- Only Pending requests can be approved, rejected or cancelled.
- Approved leave reduces the balance. Rejected and cancelled leave do not.
- A new request cannot overlap another Pending or Approved request of the same employee.

## Author

V.Saivignesh
