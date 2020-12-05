Notes about virtual environments (for Ubuntu 18.04 operating system):  
I will create an isolated environment for learning Django.  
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
installing packages as usual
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
-info about django  