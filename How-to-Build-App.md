# Frontend & Local Testing of Website
To experiment with the frontend of our server, there are two parts: `home.html` and `userLogin.html`. Choose which file you want to view and then use Live Server to view the page. Of course, for full functionality `app.py` needs to be running and `recipe.py` needs to have a working API key for Spoonacular as that is where we pull recipes from.

## GitHub Pages
The GitHub page for this project can be found [here](https://cse110-fa21-group32.github.io/cse110-fa21-group32/source/userLogin.html). This is hosted from the `main` branch and is the branch used for development. This page is usable with a local backend server at `127.0.0.1:5500`.

## Deploy
There's a few steps leading up to deployment for our app. First off, the app can be found [here.](https://www.home.cookez.click/userlogin) As part of our continuous development, this is automatically deployed from our `deploy` branch. Essentially, we use Netlify for our front-end, but we also have a server-side backend that runs continuously on AWS (`app.py`). The link for the backend is `cookez.click`. To allow for any changes made in the repo to appear on the hosted website, make sure to merge changes from your branch into `main`, and then merge those changes into `deploy`.

# Backend
The backend for our app continuously runs on AWS and is centered around a Flask app. Contact one of our backend team members (Ke in particular) for AWS credentials. In any case, the build process begins for the backend is first pulling the most recent files from the repo. After that, here are the commands that can be used in an AWS terminal to run `app.py` continuously in the background (assuming you are in the repo folder on AWS):

1. `screen -r server`
2. `sudo nohup python3 source/backend/app.py`
3. `screen -d`

After that, run `ps -a` and you should see two Python3 processes running.

To shut down the server, use these commands:

1. `screen -r server`
2. `fg`
3. `Ctrl+C`
4. `screen -d`

Running `ps -a` at this point should reveal no Python3 processes.

Dependencies:
There are a few Python modules that need to be installed for our app to run. On your local machine, you can run `pip freeze` and that will print out a list of the dependencies for you. Here's a copy of it's output.

```
certifi==2021.10.8
charset-normalizer==2.0.8
click==8.0.3
colorama==0.4.4
Flask==2.0.2
Flask-Cors==3.0.10       
idna==3.3
itsdangerous==2.0.1      
Jinja2==3.0.3
MarkupSafe==2.0.1        
requests==2.26.0
six==1.16.0
urllib3==1.26.7
Werkzeug==2.0.2
```

Use `pip install (insert module here)` to install anything that might be missing.

## Local
As aforementioned, navigate to the `source/backend` folder and run `app.py` to have the backend run locally.
## Deploy
As mentioned previously, the backend is hosted on AWS here: `cookez.click`. This link doesn't actually do anything, it's just what is used in our code to make calls to our backend.