# Installation Guide

This guide will help you set up and run the **Printing Shop Transaction System (Web)** in your local development environment.

### Prerequisites

* **Python 3.x**: Ensure you have Python 3.6 or higher installed on your system. You can download it from [python.org](https://www.python.org/downloads/).
* **Git**: Required to clone the repository. Download from [git-scm.com](https://git-scm.com/downloads).
* **Visual Studio Community 2022**: With the "Python development" workload (including "Python web support") installed.

### Steps

1.  **Clone the Repository:**
    Open your terminal or command prompt and run:
    ```bash
    git clone [https://github.com/Mejez6603/Printing-System-Web.git](https://github.com/Mejez6603/Printing-System-Web.git)
    cd Printing-System-Web
    ```
    (Note: Replace `Printing-System-Web` if your repository name is different)

2.  **Create and Activate Virtual Environment (in Visual Studio):**
    * Open the `PrintingSystemWeb.sln` file in Visual Studio.
    * In **Solution Explorer**, right-click on **"Python Environments"**.
    * Select **"Add Environment..."**.
    * Choose **"Virtual environment"**, keep the default name (e.g., `env`), select your Python 3.x interpreter, and click **"Create"**. This will create the `env` folder and set it as your project's default environment.

3.  **Install Dependencies:**
    The project relies on Flask, SQLAlchemy, and Flask-SQLAlchemy.
    * In **Solution Explorer**, right-click on your newly created virtual environment (e.g., `env (Python 3.13)`).
    * Select **"Manage Python Packages..."**.
    * In the package manager window, search for and install:
        * `Flask`
        * `SQLAlchemy`
        * `Flask-SQLAlchemy`
    * Alternatively, use the Visual Studio **Terminal** (View > Terminal) and run:
        ```bash
        .\env\Scripts\python.exe -m pip install Flask SQLAlchemy Flask-SQLAlchemy
        ```
        (Replace `env` with `venv` if that's your virtual environment folder name).

4.  **Prepare Assets:**
    * The `site.db` SQLite database file will be automatically created in your project's root (`PrintingSystemWeb/site.db`) on the first successful run of the application.
    * Ensure your `logo.png` image file is located in `PrintingSystemWeb/static/images/logo.png`. Create the `images` folder inside `static` if it doesn't exist.

### Running the Application

1.  **Start the Server:**
    * In Visual Studio, ensure your `PrintingSystemWeb` project is selected in Solution Explorer.
    * Press **`F5`** (or click the green "Play" button in the toolbar).
    * A console window will open, indicating that the Flask server is running (e.g., `* Running on http://127.0.0.1:5000`).
    * Your default web browser should automatically open to `http://localhost:5000/`. If not, manually navigate there.

2.  **Migrate Historical Data (Optional - Run Once):**
    * If you have an old `records.csv` file from your desktop application and want to import its data into the new database:
        * Place your `records.csv` file in the `database/` folder of your *original desktop application project* (e.g., `C:/Users/YourUser/PycharmProjects/PythonProject/PrintingSystem/database/records.csv`).
        * While your Flask app is running, open your web browser and navigate to:
            `http://localhost:5000/migrate-data`
        * You should see a success message in JSON format. This will populate your `site.db`.

---