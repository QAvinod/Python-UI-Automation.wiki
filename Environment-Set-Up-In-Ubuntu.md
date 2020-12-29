Installation
--------------
1. Install Pychram (https://www.jetbrains.com/pycharm/download/#section=windows)
1. Install required python version Eg:2.7 or 3.7 (https://www.python.org/downloads/)
1. Download (https://bootstrap.pypa.io/get-pip.py)
    1. vinodkumar@vinod:~$ mkdir python_automation
    1. vinodkumar@vinod:~/python_automation$ sudo python3.7 ~/Desktop/get-pip.py
    1. vinodkumar@vinod:~/python_automation$ sudo pip3.7 install virtualenv
    1. vinodkumar@vinod:~/python_automation$ virtualenv --python=python3.7 xyz

Create SSH key for praticular machine
-------------------------------------
ssh-keygen (Later i will provide the full details)

Clone Reprository from Git account
----------------------------------
vinodkumar@vinod:~/python_automation$ git clone git@github.com:Vinod-E/API-Automation.git

activate your virtual environment
---------------------------------
vinodkumar@vinod:~/python_automation$ source python3.7/bin/activate

vinodkumar@vinod:~/python_automation/API-Automation$ source ../python3.7/bin/activate

(python3.7) vinodkumar@vinod:~/python_automation/API-Automation$ pip

Requirement.txt contains packages and their versions which we required in framework
-----------------------------------------------------------------------------------
(python3.7) vinodkumar@vinod:~/python_automation/API-Automation$ pip3.7 install -r requirements.txt

set your local or fork repository
---------------------------------
(python3.7) vinodkumar@vinod:~/python_automation/API-Automation$ git remote set-url origin git@github.com:maheswarv/UI-Automation.git

1. **git remote -vv** check whether it sets correctly or not

set your upstream repository
---------------------------------
(python3.7) vinodkumar@vinod:~/hirepro_automation/API-Automation$ git remote add url upstream git@github.com:Vinod-E/UI-Automation.git

1. **git remote -vv** check whether it sets correctly or not