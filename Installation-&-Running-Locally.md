# 🛠️ Installation & Running Locally

This page provides the necessary steps to set up and run the **Nexus Marketplace** web application on your local machine.

## Prerequisites

Before starting, ensure you have the following installed on your system:

* **Python 3:** The project requires Python 3.7 or newer.
* **Git:** Required to clone the project repository.
* **A Text Editor/IDE:** Such as Visual Studio Code, for viewing or modifying the code.

## Step 1: Clone the Repository

First, use Git to clone the project repository to your local machine:

```bash
git clone https://github.com/Levskitron/nexus_marketplace
cd nexus_marketplace
```

## Step 2: Install Dependencies
The project relies on several Python packages, including Flask and Flask-SQLAlchemy. We will install all required packages directly into your environment using the included `requirements.txt` file.

⚠️ Note: For simplicity, these instructions avoid using a Python Virtual Environment (venv). If you prefer to keep your global Python environment clean, it is strongly recommended to research and use a VENV instead (python -m venv venv).

Run the following command in the `nexus_marketplace/` root directory:
```bash
pip install -r requirements.txt
```

## Step 3: Run the Application
Once the dependencies are installed, you can launch the Flask development server.

Run the following command from the root nexus_marketplace/ directory:
```bash
python app.py
```
### Expected Output
If the application starts successfully, you should see output in your terminal similar to this:
```bash
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 342-624-071
```

## Step 4: Access the Marketplace
Open your web browser and navigate to the local address provided in the terminal:

http://127.0.0.1:5000/

The application is now running and ready for testing!

---

### 🛑 Stopping the Server
To stop the Flask development server, simply press `CTRL + C` in the terminal window where the application is running.