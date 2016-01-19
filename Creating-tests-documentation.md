# Creating Tests for the Steam-Rest API

The Steam-Rest project uses [FrisbyJS](http://frisbyjs.com/) to test the API. It is run through [Jasmine](http://jasmine.github.io/) and is based on [nodejs](http://nodejs.org/).

How to properly create a test for the API has been described in the following steps - 

## Step 1 - Get the repository

### Step 1.1 - Fork the repository

Login with Github and then visit https://github.com/societyserver/steam-rest

Click "Fork" on the Top-Right Corner of the Repo.

### Step 1.2 - Clone the Repo

Clone the forked repository on you computer using

```
git clone https://github.com/[YourUsername]/steam-rest.git
```

### Step 2 - Install Node.js

Get node.js for your system from `https://nodejs.org/download/release/latest/` and install

### Step 3 - Install Jasmine

Open Command Prompt / Terminal and run

```
npm install -g jasmine-node
```
This will install the Jasmine module globally on your computer. Remember to add the -g.

### Step 4 - Install Frisby

Use your Terminal / Command Prompt to access the locally cloned repository.
Use this command in the community-calendar directory to install Frisby
```
npm install frisby
```
Remember to execute this **inside** the community-calendar directory

**At this point, you are ready to create your tests and then test your script**

## Step 5 - Create the tests

**No API Keys are needed to use the API. The Base Url of the API is**
```
http://dev-back1.techgrind.asia/scripts/rest.pike?request=
```