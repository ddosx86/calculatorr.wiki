# download code
open terminal and make sure git is already install

`sudo apt update && sudo apt upgrade`

`sudo apt install git`

then install the code of calculatorr

`git clone https://github.com/ddosx86/calculatorr.git`

## configure your machine

`cd calculatorr`

install python if it isn't already made

`sudo apt install python3`

then run the installation program

`./installer`

if it didn't work do it manually:

`mkdir ~/.local/bin`

`mv calculatorr ~/.local/bin/calculatorr`

`mv logo.txt ~/.local/bin/logo.txt`

`mv help.txt ~/.local/bin/logo.txt`

`mv requirements.txt ~/.local/bin/requirements.txt`

`cd ~/.local/bin`

`python3 -m venv venv`

`source venv/bin/activate`

`pip install -r requirements.txt`

`deactivate`

`rm requirements.txt`

`cd`

`echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc`
here ~/.zshrc is a exemple just put your shell configuration file

`source ~/.zshrc`
here too

congratulation you have install calculatorr 

### first run

and finally you can run it with this command

`calculatorr`