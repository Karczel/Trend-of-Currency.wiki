## Note:
if tk combobox choices went beyond window span,  <br/>
move the tk screen down so that it will display combobox choices upwards instead of downwards. <br/>
### There are 2 places that will require some time to load:
* Open for the first time per session.
* Changing the main currency in first page.
But other than that, other features shouldn't take longer than a minute.

## How to install
In your terminal, do the following: <br/>
``` 
git clone https://github.com/Karczel/Trend-of-Currency
 ```

## How to run:
### Go to Project directory: <br/>
``` 
cd <cloned project directory>
 ```
to get ```<cloned project directory>```;
find your cloned project and get its directory from its properties.

### Create a virtual environment: <br/>
Mac: <br/>
``` 
python -m venv env
 ```

Windows: <br/>
```
.\env\Scripts\activate (This is the concept)
```
```
. env/bin/activate
```

### Install all requirements in requirements.txt: <br/>
``` 
pip install -r requirements.txt
 ```

### Run app.py in your Python virtual environment:<br/>
```
python3 app.py
```
