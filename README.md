# CST8919 Lab 1: Implementing User Login with Flask and Auth0

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8919 DevOps - Security and Compliance

**Semester**: Summer 2026

---

## Demo Video

https://youtu.be/7S1NxsnkUW4

---

## Instructions

### Installing the Repo
1) Go to the directory you want to install the repository in
2) use git clone https://github.com/JChen-AC/CST8919_Lab1.git
3) CD into the created directory CST8919_LAB1

### Installing Dependencies 
1) Create a python virtual environment using
    ```
    python -m venv venv
    ```
2) Activate the virtual environment using
    ```
    source venv/bin/activate
    ```
3) Install the libraries 
    ```
    pip install -r requirements.txt
    ```

### Setting up Auth0
#### Dashboard (How)
1) Go to [Auth0](https://auth0.com/)
2) Create account
3) Create a new Application by hitting Create Application
    1) Enter a name for the applicatoin
    2) Choose Regular Web Application
    3) Hit Create
4) Select Applications in the Applications dropdown found in the navigation bar 
5) Choose the application that was just created
6) Go to the Settings tab
7) Configure
- Allowed Callback URLS : http://localhost:5000/callback
- Allowed Logout URL: http://localhost:5000
- Allowed Web Origins: httphttp://localhost:5000
8) Save the changes 

### Setting up the Environment variables 
1) Create a .env file in the root directory of the project
2) Add the following Environment variables 
```
AUTH0_DOMAIN=YOUR_AUTH0_DOMAIN
AUTH0_CLIENT_ID=YOUR_CLIENT_ID
AUTH0_CLIENT_SECRET=YOUR_CLIENT_SECRET
AUTH0_SECRET=YOUR_GENERATED_SECRET
AUTH0_REDIRECT_URI=http://localhost:5000/callback 
```
3) Go to the settings tab of the Auth0 application ([follow steps 4-6 of Dashboard (How)](#dashboard-how))
4) Replace YOUR_AUTH0_DOMAIN with the "Domain" in the Basic information section
5) Replace YOUR_CLIENT_SECRET with the "Client ID" in the Basic information section
6) Replace AUTH0_CLIENT_SECRET with the "Client Secret" in the Basic information section
7) Genereate a secret with: 
`openssl rand -hex 64`
8) Replace AUTH0_SECRET with the generated hash 
9) Replace AUTH0_REDIRECT_URI with the "http://localhost:5000/callback"


### Running the application
#### Execute from the project root directory
1) Go to the root directory of the project (/CST8919_Lab1)
2) Execute `python ./templates_static/app.y` 


#### Execute from the app.py directory
1) Go to the templates_static directory of the project (/CST8919_Lab1/templates_static)
2) Execute `python app.y` 


## Example .env

Example .env content
```
AUTH0_DOMAIN=YOUR_AUTH0_DOMAIN
AUTH0_CLIENT_ID=YOUR_CLIENT_ID
AUTH0_CLIENT_SECRET=YOUR_CLIENT_SECRET
AUTH0_SECRET=YOUR_GENERATED_SECRET
AUTH0_REDIRECT_URI=http://localhost:5000/callback 
```

See [Setting up the Environment variables](#setting-up-the-environment-variables) for instructions