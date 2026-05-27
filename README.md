# Pyhton Virtual Environment Setting up Project

- ### Create Virtual Environment and Run

  ```bash
    python -m venv venv          # create the venv
    source venv/bin/activate     # activate it (macOS/Linux)
    # venv\Scripts\activate      # activate it (Windows)
    pip install <package>        # now installs into the venv
  ```

- ### Running the Project

  - #### **With the venv activated** (simplest):

    ```bash
      source venv/bin/activate     # macOS/Linux  (venv\Scripts\activate on Windows)
      python main.py
    ```

    While the venv is active, plain `python` points to the venv's interpreter, so it'll use all the packages you `pip install`ed there.

  - #### **Without activating** — just call the venv's Python directly:

    ```bash
      venv/bin/python main.py      # macOS/Linux
      venv\Scripts\python main.py  # Windows
    ```

    This is handy for scripts, cron jobs, or when you just don't want to bother with activation.

> Additionaly: For VS Code if Python extensions are installed from bottom-right corner we can select the environment.

> If you encounter issues after virtual environment creation with `activate` script presence, try to install this package `sudo apt install python3.14-venv`.