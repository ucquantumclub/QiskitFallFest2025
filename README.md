# Qiskit FallFest 2025
⚠️ `workshop.ipynb` we will uploaded 15 minutes before the workshop starts
## Setup Guide

Welcome! 🎉  
This workshop uses **Qiskit** to explore foundational quantum algorithms on simulators.  
You have two options for setup:

- **Option A:** Local Python setup (VS Code or IntelliJ)
- **Option B:** Browser-based setup (Google Colab — no installation required)

You only need **one** of these setups to participate.

---

## 🧩 Option A: Local Setup (Python + VS Code or IntelliJ)

### 1. Install Python 3.10
Download and install Python 3.10.11 from the official site:

👉 [Python 3.10.11 Download](https://www.python.org/downloads/release/python-31011/)

During installation:
- On Windows: ✅ Check “**Add Python to PATH**”.
- On macOS/Linux: Verify after install with:
  ```bash
  python3 --version
  ```

- You should see something like: Python 3.10.11


### 2. Get the Workshop Files
Clone the GitHub repo or download the provided ZIP.
If using Git:

```
git clone https://github.com/ucquantumclub/QiskitFallFest2025
```

If you have a ZIP:
- Unzip it
- Open the folder in VS Code (https://code.visualstudio.com/download) or IntelliJ 

### 3. Create and Activate a Virtual Environment
We’ll use a venv to keep dependencies isolated.

``` bash
python3 -m venv venv
source venv/bin/activate
```

OR

``` powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

You’ll know it’s active when your terminal prompt starts with (venv).

### 4. Install Dependencies
Install everything from the provided requirements.txt:

``` pip install -r requirements.txt ```

### 5. Open the Project in VS Code or IntelliJ
**VS Code**
- Open the folder (File > Open Folder)
- Select the Python interpreter from ./venv
  - Ctrl+Shift+P / Cmd+Shift+P → “Python: Select Interpreter”
- Open the workshop notebook (workshop.ipynb)
- Test it

**IntelliJ / PyCharm**
- Open the repo folder as a project
- Select the interpreter from ./venv
- Open the .ipynb notebook or .py files and run

## 🌐 Option B: No-Install Setup (Google Colab)

If local setup is tricky or restricted, you can run everything in the browser using Google Colab.

**1. Open Colab**
Go to Google Colab and sign in with a Google account.

**2. Load the Workshop Notebook**

**In Colab:**
- Click File > Open notebook...
- Go to the GitHub tab
- Paste the workshop repo’s GitHub URL
- Select the main notebook (e.g. workshop.ipynb)
- Click Open
- Alternatively: File > Upload notebook (the workshop.ipynb file from the repo)

**3. Install Dependencies**
- Run the cell with installation commands

**4. Save Your Work**
- Use File > Save a copy in Drive to save your progress.
- You can later File > Download .ipynb to keep a local copy.

## Test your local setup
- Run ```env_test.ipynb``` to check your setup