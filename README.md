**NEMO**

**PROJECT DESCRIPTION**:-
Nemo is a website based on the concept of lost and found specially made for college students.It is a platform where students can report lost or found belongings and search for items reported by others.The application helps connect students who have lost their belongings with those who have found them. It is built using Python and Flask.

**FEATURES**:-
- Report a lost item with its relevant details.
- Report an item that you have found.
- Search for lost and found items.
- Filter items based on their type and category.
- View the number of matching search results.

**REQUIREMENTS**:-
- Python
- pip (Python package installer)
- Flask
- python-dotenv

**INSTALLATION & SETUP**:-
1. Download or clone the repository.
Obtain project files from Github.
      
2. Open the project folder in the terminal.
Following commands should be executed inside project directory

3. Create a virtual environment.

```powershell
python -m venv .venv
```

This creates a separate environment for the Nemo project to install and manage its Python packages without affecting other projects.

4. Activate the virtual environment.

```powershell
 .\.venv\Scripts\Activate.ps1
 ```

This activates the virtual environment so that the commands you run use the packages installed for Nemo.

5. Install the required libraries.

```powershell
python -m pip install -r requirements.txt
 ```

This installs all the Python packages required to run Nemo, including Flask and python-dotenv.

6. Configure the .env file.

- The user must create a .env file in the project's root folder.
- They can copy the existing .env.example file instead of creating everything manually.
- The file contains important configuration settings, such as SECRET_KEY and ADMIN_PIN.
- The user should replace the placeholder values with their own values.

```powershell
Copy-Item .env.example .env
 ```
This creates a .env file using .env.example as its template.

7. Initialize the database.

```powershell
python setup_db.py
 ```

This creates the database and the tables needed to store lost and found item details.

8. Run Nemo.

```powershell
python run.py 
 ```
 
This starts the Nemo web application on your local computer.

9. Open the application in a browser.

The user can open a web browser and visit the local address to access the application.
http://127.0.0.1:5050

**CONFIGURATION**:-
Variable	          Description
SECRET_KEY	          Secret key used by the application.
ADMIN_PIN	          PIN used to access the admin section.
PORT	                Port on which Nemo runs.
HIDE_AFTER_DAYS	    Number of days used to determine when older items are hidden.
PORT defaults to 5050 & HIDE_AFTER_DAYS defaults to 30.

**HOW TO USE NEMO**:-
1. Report a lost item – Open the lost item form, enter the required details and submit it.
2. Report a found item – Open the found item form, enter the details and submit it.
3. Search for items – Use the search bar to find relevant items.
4. Filter items – Use the available filters, such as item type and category.
5. Access the admin section – Open the admin page and enter the configured admin PIN.

**Project Structure**:-
```text
nemo/
│
├── app/                          # Main application code
│   │
│   ├── static/                   # Static resources
│   │   └── style.css             # Web page styling
│   │
│   ├── templates/                # HTML templates
│   │   ├── _card.html            # Reusable item card template
│   │   ├── admin.html            # Admin page
│   │   ├── admin_login.html      # Admin login page
│   │   ├── base.html             # Shared page layout
│   │   ├── index.html            # Homepage
│   │   ├── item.html             # Individual item details
│   │   ├── manage.html           # Item management page
│   │   ├── report.html           # Lost and found reporting form
│   │   └── reported.html         # Report confirmation page
│   │
│   ├── admin.py                  # Admin functionality
│   ├── db.py                     # Database operations
│   ├── items.py                  # Item-related functionality
│   ├── matcher.py                # Item matching logic
│   ├── schema.sql                # Database structure
│   └── __init__.py               # Application initialization
│
├── data/                         # Sample data
├── tests/                        # Automated tests
│
├── .env.example                  # Configuration template
├── .gitignore                    # Git ignore rules
├── LICENSE                       # Licensing information
├── README.md                     # Project documentation
├── requirements.txt              # Python dependencies
├── run.py                        # Starts the application
└── setup_db.py                   # Database initialization
```

**SCREENSHOTS**:-

### Homepage

![Nemo Homepage](homepage.jpeg)

### Lost item form

![Lost item form](lost-item.jpeg)

### Found item form

![Found item form](found-item.jpeg)

### Admin login 

![Admin login page](admin.jpeg)

**TESTING**:-
- Nemo uses automated tests located in tests/test_app.py.
- The tests can be executed from the project's root directory.
- The command used to run them is:

```powershell
python -m unittest discover -s tests
```
To run six test checks

Get-Content tests\test_app.py | Select-String "def test_"


Test	                                    What it verifies
test_report_message_and_return	      Reporting an item, its confirmation message and return functionality.
test_bad_report_is_rejected	            Invalid item reports are rejected.
test_old_items_are_hidden	            Older items are hidden according to the application's rules.
test_possible_matches	                  The application identifies potential matching items.
test_api_hides_private_fields	            Private information is excluded from API responses.
test_admin_needs_pin	                  Administrator access requires a PIN.

All 6 tests passed the local test run.

**LICENSE**:-
## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
