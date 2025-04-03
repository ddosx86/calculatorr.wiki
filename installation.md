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

then configure your python venv

`python3 -m venv venv`

activate it

`source venv/bin/activate`

then install dependencie

`pip install -r requirements.txt`

after this do this

`deactivate`

### first run

and finally you can run it with this command

`python3 calculatorr.py`