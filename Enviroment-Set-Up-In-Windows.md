Installation
------------
1. Install Pychram (https://www.jetbrains.com/pycharm/download/#section=windows)
1. Install required python version **Eg:2.7 or 3.7** (https://www.python.org/downloads/)
1. Install git (https://git-scm.com/downloads)

Create SSH key for praticular machine
--------------------------
1. Open bash.exe (C:\Program Files\Git\bin)
1. Follow the page (https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
1. Copy the SSH Key (C:\Users\EMPID\.ssh)
1. Save in Git account under settings section

Clone Reprository from Git account
----------------------------------
E:\hirepro_automation>git clone git@github.com:Vinod-E/API-Automation.git

Create virtual environment
----------------------
Once open the pychram it will ask to configure the **Configure interpeter**
Create Enviroment Outside the project folder

set your local or fork repository
---------------------------------
E:\hirepro_automation\UI-Automation>git remote set-url origin git@github.com:maheswarv/UI-Automation.git

1. **git remote -vv** check whether it sets correctly or not

set your upstream repository
---------------------------------
(python3.7) vinodkumar@vinod:~/hirepro_automation/API-Automation$ git remote add url upstream git@github.com:Vinod-E/UI-Automation.git

1. **git remote -vv** check whether it sets correctly or not