# Installation and Setup

Follow these steps to get the Habit Tracker CLI running on your system.

## Prerequisites

*   Python 3.8 or newer

## Step-by-Step Guide

**1. Clone the Repository**

Open your terminal and clone the repository.
    ```bash
    git clone https://github.com/Sydefix/habit-tracker.git
    cd habit-tracker
    ```

**2. Create and Activate a Virtual Environment**

Setup the environment.

*   **On macOS / Linux:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

*   **On Windows:**
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

**3. Install Dependencies**

The project's dependencies are listed in the `pyproject.toml` file following modern standards in python packaging.

*   **Development Environment** 
    ```bash
    pip install -e ".[dev]"
    ```
    This will install `SQLAlchemy`, `click`, and `pytest`.

*   **Production environment**
    ```bash
    pip install -e .
    ```
    This will install `SQLAlchemy` and `click`, but it will not install `pytest` and its dependencies.

**4. Verify the Installation**
    
You can verify that the application is set up correctly by running the main script with the `--help` flag. This will also create your initial `production_habits.db` file.

*   ** **
    ```bash
    habit --help
    ```

You should see a list of available commands. Congratulations, you are ready to start tracking your habits!

**Next Step:** Head over to the **[[User Guide: Command-Line Usage]]** to learn how to use the application.