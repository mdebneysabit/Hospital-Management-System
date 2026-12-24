# Hospital patient management system

A C++ console program that takes a list of patients and serves the emergency cases before the normal ones. I wrote it to practise linked lists, queues and stacks.

Each patient has a name, a contact number and a condition: 1 for emergency, 2 for normal.

## How it works

1. You enter the number of patients, then the details of each one. They are stored in a singly linked list that I wrote myself.
2. The records go from the list into a queue, which prints them in the order they were entered.
3. The queue is split into two stacks, `s1` for emergency patients and `s2` for normal patients. Both are printed.
4. Pressing Enter serves the next patient. The emergency stack is emptied first.

The queue and stacks come from the C++ standard library. The three print functions are recursive.

## Example

With these four patients:

| Entered | Name | Condition |
|---:|---|---|
| 1 | Rahim | 2 (normal) |
| 2 | Karim | 1 (emergency) |
| 3 | Sakib | 2 (normal) |
| 4 | Hasan | 1 (emergency) |

the program serves Karim, Hasan, Sakib, Rahim. The normal patients come out in reverse order of arrival because of the way the records move between the queue and the stacks.

## Build and run

```bash
git clone https://github.com/mdebneysabit/Hospital-Management-System.git
cd Hospital-Management-System
g++ "Hospital Management System.cpp" -o hospital
./hospital
```

The code includes `conio.h` and calls `getch()`, so it builds on Windows with MinGW. On macOS or Linux you need to replace those first.

## Known problems

- After the last patient is served, the program keeps calling itself and crashes.
- Names can't contain spaces.
- A condition other than 1 or 2 is accepted, and that patient is never served.
- Nothing is saved to a file, and the list nodes are never freed.

A priority queue would be a better fit than two stacks, since it could keep arrival order within each group.

## Author

Md Ebney Sabit, Department of Computer Science and Engineering, Daffodil International University
