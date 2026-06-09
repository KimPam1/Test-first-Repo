python3 --version
Python 3.14.x
Install Homebrew(pacakage manager)
bin/bash -c "$(curl -fsSL http://raw.githubuserontent.com/Homebrew/install/HEAD/install.sh)"
Add Homebrew to your PATH (IMPORTANT)
Search and copy code from net
Install python using homebrew
brew install python
berify python istallation 
python3 --version
python 3.14
pip3 --version
Run python3
python3
>>>> (result)
exit()
you can type python instaed of python3. run below command
echo 'alias python=python3' >> ~/.zshrc
source ~/.zshrc

test python --version

If Python is not found in VS Code -type in terminal
which python3
response back - /opt/homebrew/bin/python3
If not, restart VS Code - cmd + Q (reopen VS code) Fixes 90% path issues on mac
Insall Python Extension in VS Code 
In Extension Install python by microsoft
Press CMd + shft + P
Type Python : Selector interpreter
Choose the interpreter that shows
Python 3.14.2 ('/opt/homebrew/bin/python3')
Confirmn Python dependencies (pip + venv)
pip3 list
this installed all dependencies
Create virtual envnt
python3 -m venv venv
Activate:
run code: source venv/bin/activate
You'll see (venv)%
Now check Python in venv
python --version
pip --version
Install your first deoendencies
pip install requests
test quickly in bash
python
Type in IDE
import requests
print(requests.__version__)
EXIT
exit()
Common Issues: 
Python runs in terminal but not on VS Code ==> Select interpreter
Module not found ==> Activate venev
Worng Python Version ==> Check interpreter path
pip install but import fails ==> pip not Pythin -> use venv
How to check if Homebrew Python exits Run: ls /opt/homebrew/bin/python3
if it exist -> great
If not install it
Brew Inatall python 
Confirm Homebrew Python version
/opt/homebrew/bin/python3 --version
Update the path so HomeBrew python is preferred 
Add Homebrew before system paths
Run bash command:
echo 'export PATH= "/opt/homebrew/bin:$PATH" ' >> ~/.zprofile
Source ~/.zprofile
Restart VS Code Cmd + Q
Check again
which python3
expected result : /opt/homebrew/bin/python3
Tell VS code to use correct interpreter
cmd + Shift + P
Select Python : Select Interpreter
Choose : Python 3.14.2 ('/opt/homebrew/bin/python3 ')
End of file
