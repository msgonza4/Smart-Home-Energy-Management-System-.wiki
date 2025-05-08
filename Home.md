Welcome to the Smart Home Energy Management System Wiki

This project aims to develop a Python-based Energy Management System that interprets simulated data, stores it in a database, and allows access and display through a separate Python file. The system establishes a connection between a Virtual Machine and a Raspberry Pi to simulate real-world energy data collection and management.


Key Sections:

[Objective](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#objective)

[Background](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#background)

[Methodology](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#methodology)

[Key Findings](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#key-findings)

[Recommendations](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#recommendations)

[Conclusion](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#conclusion)

[Project Milestones](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#project-milestones)

[Materials List](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#materials-list)

[Deliverables](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#deliverables)

[Professional Accomplishments](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#professional-accomplishments)

[References](https://github.com/msgonza4/Smart-Home-Energy-Management-System-/wiki/_new#references)




**🎯 Objective**
The primary goal of this Python project is to create an Energy Management System that interprets simulated data, stores it in a database, and then allows it to be accessed and displayed through a separate Python file. The system establishes a connection between a Virtual Machine and a Raspberry Pi to simulate real-world energy data collection and management.


**🧠 Background**
Energy Management Systems are essential for companies to track energy consumption data effectively. Such systems provide consistent updates on energy usage, enabling better decision-making and efficiency improvements.


**🛠️ Methodology**
* Data Collection: Simulate energy data using a Python script on Raspberry Pi.

* Feature Selection: Identify data sources and establish a connection using the CSEC/CIS IP address.

* Model Development: Design and connect scripts between Raspberry Pi and Virtual Machine to collect data.

* Evaluation: Create visualizations like dot plots to track data over time.

* Integration: Develop a program that links two separate devices for data tracking.


**📊 Key Findings**
* Successfully connected Raspberry Pi and Virtual Machine.

* Tracked data between the two devices using a table.

* Utilized Python scripts and HTML files for core functionalities.


**💡 Recommendations**
* Develop more software solutions like this for energy management.

* Invest further in the energy management field for future applications.

* Explore methods to connect more than two devices for comprehensive data tracking.


**🧾 Conclusion**
The project successfully tracked energy data by connecting two devices, relying heavily on terminal operations and web development to create a functional website for data visualization.


**🗂️ Project Milestones**
* Milestone 1: Set up VirtualBox (Cloud Server)

Installed and configured a virtual cloud server using VirtualBox with Ubuntu as the guest OS. Set up Python, Flask, and SQLite to support backend development for receiving and processing energy data.

* Milestone 2: Configure Raspberry Pi for Simulated Data

Configured Raspberry Pi to generate and send simulated energy data (e.g., energy consumption, voltage, current) to the Flask server on the Virtual Machine at 10-second intervals.

* Milestone 3: Store and Process Data on VirtualBox

Designed and implemented a data handling system using SQLite and Flask on the VirtualBox server. Created API endpoints to accept incoming data and retrieve stored energy data with time-based filtering.

* Milestone 4: Develop Python UI for Data Visualization

Created a Python script that fetches data from the Flask server and displays it based on user input. Implemented features to graph energy consumption and display voltage and current readings.

* Milestone 5: Assemble Deliverables

Compiled all milestones into a comprehensive slideshow and report, including an introduction, context, video demonstration, and detailed analysis of each milestone.


🧰 Materials List
* Raspberry Pi

* Laptop running Ubuntu Virtual Machine

* Flask server


📦 Deliverables
* Comprehensive Report

* GitHub Repository

* GitHub Wiki



🧑‍💼 Professional Accomplishments
* Gained understanding of Flask server operations.

* Learned to manage communications between devices and APIs.

* Developed proficiency in using GitHub for project documentation and workflow structuring.



📚 References
* 1. Create your own Raspberry Pi network testers. (2018, July 16). Raspberry Pi Forum.

* 1. Run script requiring network before shutdown or reboot. (2023, December 13). Raspberry Pi Forum.

* 1. Gonzalez, M. (2025). Smart Home Energy Management System Project • MSGONZA4. GitHub.

* 1. Parzibyte. (2024, July 19). Creating an API rest with python, flask and sqlite3. Parzibyte’s blog.

* 1. pi, python. (n.d.). sqlite2rest. Client challenge.

* 1. Nside. (n.d.). NSIDE/sqlite2rest: Automatic restful openapi server from a sqlite database. GitHub.

* 1. Python - running a while loop inside flask method - Stack Overflow.

* 1. Python - run while loop concurrently with flask server - Stack Overflow.

* 1. Overflow, S. (2021). Python - how many concurrent requests does a single flask process receive? - Stack Overflow.