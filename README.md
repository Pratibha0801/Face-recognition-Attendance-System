# Face Recognition Attendance System

This project implements a real-time face recognition attendance system using Python, OpenCV, and the `face_recognition` library. It identifies individuals from a live webcam feed and logs their attendance.

## ✨ Features

* **Real-time Face Detection:** Utilizes OpenCV for efficient face detection in live video streams.
* **Face Recognition:** Employs the `face_recognition` library to compare detected faces against a database of known individuals.
* **Attendance Logging:** Automatically records recognized individuals' names, along with the current time and date, into a `Attendance.csv` file.
* **Scalable Database:** Easily extendable by adding new images of individuals to a designated folder.

## 🚀 Getting Started

Follow these instructions to set up and run the project on your machine.

### Prerequisites

* **Python 3.10+**: It's highly recommended to use a Conda environment for dependency management.
* **Xcode Command Line Tools** (macOS):
    ```bash
    xcode-select --install
    ```
* **Homebrew** (macOS):
    ```bash
    /bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
    ```
* **CMake** (macOS - installed via Homebrew):
    ```bash
    brew install cmake
    ```

### Installation

1.  **Clone this repository** (or download the project files).
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd Face-recognition-Attendance-System-Project
    ```
    (If you are just creating a new repo, skip `git clone` and just navigate to your project folder.)

2.  **Create and Activate a Conda Environment:**
    ```bash
    conda create --name face_recognition_env python=3.10
    conda activate face_recognition_env
    ```

3.  **Install Required Libraries:**
    ```bash
    conda install -c conda-forge opencv dlib face-recognition numpy
    ```
    * **Note:** The installation of `dlib` can take a significant amount of time (5-30 minutes) as it compiles C++ code. Please be patient and do not close the terminal.

### Project Setup

1.  **Create `Images_Attendance` Folder:** Inside your main project directory, create a new folder named `Images_Attendance`.
    ```
    Face-recognition-Attendance-System-Project/
    ├── Images_Attendance/  <-- Create this folder
    │   ├── person_a.jpg
    │   ├── person_b.png
    │   └── ...
    ├── AttendanceProject.py
    ├── main.py
    └── Attendance.csv    <-- This file will be created/updated automatically
    ```

2.  **Add Known Faces:** Place clear, front-facing images of the individuals you want to recognize into the `Images_Attendance` folder. Use filenames that reflect the person's name (e.g., `elon_musk.jpg`).

3.  **Grant Camera Permissions (macOS):**
    * Go to **System Settings > Privacy & Security > Camera**.
    * Enable camera access for your **Terminal** application (or your code editor if you run from there).
    * **Restart your Terminal app** completely for changes to take effect.

## ▶️ How to Run

1.  Ensure your `face_recognition_env` Conda environment is active:
    ```bash
    conda activate face_recognition_env
    ```

2.  Run the main attendance script:
    ```bash
    python AttendanceProject.py
    ```

3.  A webcam feed window will open. Position faces in front of the camera for recognition.

## 🛑 How to Stop

To stop the program, click on the **webcam feed window** to make it active, then press the **'q' key** on your keyboard.

---# Face-recognition-Attendance-System
