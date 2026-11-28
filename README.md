# Hospital Patient Management System

A console-based **Hospital Patient Management System** developed using C++. This project demonstrates the practical implementation of fundamental data structures, including **Singly Linked List, Queue, and Stack**, to manage patient records and organize patient services based on medical priority.

The system separates emergency patients from normal patients and provides service to emergency patients first.

## Project Overview

The Hospital Patient Management System is designed to organize patient information and manage the order in which patients receive service.

Each patient record contains:

- Patient Name
- Contact Number
- Patient Condition (Priority)

The system uses the following priority rules:

- **Condition 1:** Emergency Patient
- **Condition 2:** Normal Patient

Emergency patients receive service before normal patients.

## Features

- **Patient Registration:** Add patient information dynamically.
- **Patient Record Management:** Store patient details using a singly linked list.
- **Queue Implementation:** Maintain the initial order of patient registration.
- **Emergency Patient Classification:** Separate emergency patients from normal patients.
- **Normal Patient Classification:** Organize normal patients separately.
- **Patient Record Display:** Display all registered patient information.
- **Priority-Based Service:** Provide service to emergency patients before normal patients.
- **Step-by-Step Service:** Press Enter to proceed to the next patient.

## Data Structures Used

### 1. Singly Linked List

Used to store patient records dynamically. Each node contains patient information and a pointer to the next node.

### 2. Queue (FIFO)

The queue stores patient records in their registration order.

**FIFO:** First In, First Out.

### 3. Stack (LIFO)

Two stacks are used to separate patients according to their condition:

- `s1`: Stores emergency patients (Condition 1).
- `s2`: Stores normal patients (Condition 2).

**LIFO:** Last In, First Out.

### 4. Recursion

Recursive functions are used to display queue and stack records while restoring their original contents after displaying them.

## Technologies Used

- **Programming Language:** C++
- **Header Files:** `bits/stdc++.h`, `conio.h`
- **Data Structures:** Singly Linked List, Queue, Stack
- **Programming Concepts:** Classes, Objects, Pointers, Dynamic Memory Allocation, Recursion

## Project Structure

```text
Hospital-Patient-Management-System/
│
├── main.cpp       # Main C++ source code
└── README.md      # Project documentation
```

## How the System Works

1. Enter the total number of patients.
2. Enter each patient's name, contact number, and condition.
3. The system stores patient information in a singly linked list.
4. Patient records are transferred into a queue.
5. Patients are separated into two stacks based on their conditions.
6. The system displays all registered patient records.
7. Emergency and normal patient records are displayed separately.
8. The service process begins with emergency patients.
9. After emergency patients are served, normal patients receive service.
10. Press Enter to proceed through the service process.

## Sample Input

```text
Enter number of patients
4

Enter data of the patient 1
Name: Rahim
Number: 01711111111
Condition: 2

Enter data of the patient 2
Name: Karim
Number: 01822222222
Condition: 1

Enter data of the patient 3
Name: Sakib
Number: 01933333333
Condition: 2

Enter data of the patient 4
Name: Hasan
Number: 01644444444
Condition: 1
```

## Patient Priority

| Patient | Condition | Category |
|---|---:|---|
| Rahim | 2 | Normal |
| Karim | 1 | Emergency |
| Sakib | 2 | Normal |
| Hasan | 1 | Emergency |

## Patient Service Order

The program serves emergency patients first, followed by normal patients.

The actual service order is:

1. Hasan – Emergency
2. Karim – Emergency
3. Sakib – Normal
4. Rahim – Normal

**Note:** The service order is reversed within each category because the program uses stacks (LIFO), not queues, for patient service.

## Compilation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/hospital-patient-management-system.git
```

### 2. Navigate to the Project Directory

```bash
cd hospital-patient-management-system
```

### 3. Compile the Program

```bash
g++ main.cpp -o hospital_system
```

### 4. Run the Application

```bash
./hospital_system
```

**Platform Note:** The source code uses `conio.h` and `getch()`, which are commonly available in Windows-oriented C++ environments but may require modification on macOS or Linux.

## Learning Objectives

This project demonstrates practical understanding of:

- Singly Linked List implementation
- Queue operations and FIFO principles
- Stack operations and LIFO principles
- Dynamic memory allocation
- Classes and objects in C++
- Pointer manipulation
- Recursive functions
- Priority-based patient management

## Limitations and Future Improvements

Possible improvements include:

- Add patient records through a more flexible input system.
- Validate patient conditions (only 1 or 2).
- Support patient names containing spaces.
- Add patient search and deletion.
- Use a priority queue for more flexible emergency prioritization.
- Add a graphical user interface.
- Store patient records permanently using file handling or a database.
- Implement proper memory cleanup for dynamically allocated nodes.

## Author

**Md Ebney Sabit**

Department of Computer Science and Engineering  
Daffodil International University (DIU)

---

*This project was developed as an academic project to demonstrate the practical implementation of data structures and object-oriented programming in C++.*
