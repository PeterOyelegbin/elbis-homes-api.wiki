## Installation
Before you start, ensure the following prerequisites are installed:
- **Python** (version 3.9)
- **Pip** (Python package manager)
  
### Steps to Install
1. **Clone the repository** to your local machine:
    ```bash
    git clone https://github.com/PeterOyelegbin/elbis-homes-api.git
    ```

2. **Navigate to the project directory**:
    ```bash
    cd elbis-homes-api
    ```

3. **Create a virtual environment**:
    On macOS/Linux:
    ```bash
    python3 -m venv env
    ```
    On Windows:
    ```bash
    python -m venv env
    ```

4. **Activate the virtual environment**:
    On macOS/Linux:
    ```bash
    source env/bin/activate
    ```
    On Windows:
    ```bash
    env\Scripts\activate
    ```

5. **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

6. **Run database migrations** to set up the SQLite database:
    ```bash
    python manage.py makemigrations
    python manage.py migrate
    ```

7. **Start the development server**:
    ```bash
    python manage.py runserver
    ```

8. Open your web browser and navigate to `http://127.0.0.1:8000/` to see the Django API view page.
