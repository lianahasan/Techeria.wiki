System Documentation goes here 

System documentation represents documents that describe the system itself and its parts. It includes requirements documents, design decisions, architecture descriptions, program source code, and help guides.

# Techeria

Techeria is an ecommerce website that displays numerous technology products (phones,
computers, tablets, TVs, etc.) to be sold. Users can select items to add to their cart and buy them
through a secure payment gateway.

## Running the project (Not making changes to the database):
1. Open PHPMyAdmin (http://localhost/phpmyadmin) or MySQL Workbench
2. Import techeria_db.sql (creates database, inserts tables)
3. Update settings.py with database password
4. Run this line in the project folder techeria_controller/: 
```
python manage.py migrate
``` 
5. Run this line to run the project:
``` 
python manage.py runserver
```

## Running the project + Making changes to the database:
1. Open PHPMyAdmin (http://localhost/phpmyadmin) or MySQL Workbench
2. Import techeria_db.sql (creates database, inserts table)
3. On PHPMyAdmin, make any changes in the database (adding tables, adding values, etc)
4. Update settings.py with database password
5. Run this line in the project folder 'techeria_controller/':
``` 
python manage.py migrate
```
6. Run this line in the same folder:
```
python manage.py inspectdb > models.py
```
7. In the newly created models.py file, only copy the code of any new tables you added or tables that you changed. 
8. Paste it into the models.py folder located in the project folder 'techeria_app\'
9. Delete the first models.py that you created.
10. Update views.py with any new tables that you created.
11. Run this line to run the project:
```
python manage.py runserver
```
12. To push changes with the updated database, export the database from PHPMyAdmin, and replace the techeria_db.sql with the updated version.

## LOGO

![LogoTECHERIA](https://user-images.githubusercontent.com/91642860/138016174-48549324-1834-46dd-8a56-82c6f16791a2.png)
_______________________________________________________________________________________________________________________________________

## Installing packages using pip and virtual environments
This guide discusses how to install packages using pip and a virtual environment manager: either venv for Python 3 or virtualenv for Python 2.
pip is the reference Python package manager. It’s used to install and update packages. You’ll need to make sure you have the latest version of pip installed.

python3 -m pip install --user --upgrade pip

python3 -m pip --version

Afterwards, you should have the latest version of pip installed in your user site:

pip 21.1.3 from $HOME/.local/lib/python3.9/site-packages (python 3.9)

**Installing virtualenv**

Note If you are using Python 3.3 or newer, the venv module is the preferred way to create and manage virtual environments. venv is included in the Python standard library and requires no additional installation. If you are using venv, you may skip this section.
virtualenv is used to manage Python packages for different projects. Using virtualenv allows you to avoid installing Python packages globally which could break system tools or other projects. You can install virtualenv using pip.

Unix/macOS
```
python3 -m pip install --user virtualenv
```

Windows
```
py -m pip install --user virtualenv
```

**Creating a virtual environment**

Unix/macOS
```
python3 -m venv env
```

Windows
```
py -m venv env
```

**Activating a virtual environment**
Unix/macOS
```
source env/bin/activate
```

Windows
```
.\env\Scripts\activate
```

**Installing packages**

Now that you’re in your virtual environment you can install packages.

Unix/macOS
```
python3 -m pip install requests
```

Windows
```
py -m pip install requests
```
