# 📝 Task Manager (To-Do List in C++)

A sleek, lightweight desktop task management application built with C++ and Windows Forms. This project demonstrates fundamental CRUD operations and persistent local data storage.

## 📸 Screenshot
<img width="404" height="536" alt="image" src="https://github.com/user-attachments/assets/a15cc3d0-e1ce-4edb-82db-8fbaf248ca64" />
<img width="405" height="536" alt="image" src="https://github.com/user-attachments/assets/70eeb6f4-ac3e-447b-a794-2add42a4c95a" />


* **Persistent Data Storage**: Tasks are never lost. The app automatically saves your list to a local `zadania.txt` file upon exit and seamlessly loads it on startup using the `System::IO` library.
* **Custom UI Design**: Features a programmatically generated linear gradient background (`System::Drawing::Drawing2D`), moving beyond standard Windows Forms components.
* **Context Menu Integration**: Right-click on any task in the list to access a hidden menu for quick editing.
* **Smart Input Handling**: Automatically prevents empty inputs, manages UI focus for seamless typing, and dynamically updates the list.

## Technologies Used
* C++ / CLI
* Windows Forms GUI
* .NET Framework (System::IO, System::Drawing)
* Visual Studio 2022

## How to Run
1. Clone this repository to your local machine.
2. Open the `.sln` file in Visual Studio 2022.
3. Build the project using the **Release** configuration.
4. Run the executable. Add tasks, close the app, and reopen it to see the persistent storage in action!

---
*Developed as a Level 1 Portfolio Project to master local file handling, application lifecycle events, and custom GUI rendering in C++.*
