To list commands, write to the terminal:  
django-admin  
Type 'django-admin help <subcommand>', for help on a specific subcommand.  
django-admin startproject [project_name]  

**running the server**   
python manage.py runserver  

**getting ready for database**   
python manage.py makemigrations  
pythob manage.py migrate (this command creates **auth_user** table for example)  

Your server starts running at your local host. Paste the link below to the browser to see it.  
http://127.0.0.1:8000/  
If you write **admin** after this address you will see the **admin login page**.  

**starting an app**   
1. python manage.py startapp [app_name]
1. Add your app to installed apps in settings.py    
1. e.g. 'app_name.apps.App_nameConfig'  
Open views.py in your app and create a register 
I will use the package below to create a user registration form.   
from django.contrib.auth.forms import UserCreationForm  

I will create an isolated environment for learning Django.  
<details>
<summary>Notes about virtual environments (for Ubuntu 18.04 operating system): </summary> 

Ref: https://www.youtube.com/watch?v=N5vscPTWKOk  
-install virtualenv package from the terminal  
pip3 install virtualenv  
-create a virtual enviroment  
virtualenv [name you want to give]  
-activating the virtual enviroment  
source [environment_name]/bin/activate  
in the prompt you will see at the top in parantheses -> (enviroment_name)
--which pip  
--which python  
installing packages to the virtual environment  
pip install numpy  
seeing the packages installed  
pip list 
pip freeze --local > requirements.txt   
-deactivativing the virtual environment  
deactivate  
-deleting the environment  
rm -rf [environment_name]/  
-to specify specific version of python    
virtualenv -p usr/bin/python3.6 [environment_name]  
</details>