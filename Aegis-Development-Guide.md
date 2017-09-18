## Step 1: Writing your first Django Project ##

https://docs.djangoproject.com/en/1.11/intro/tutorial01/

Follow the first part of the tutorial to learn how to create a Django project. Following the rest of the tutorial is optional as there are some parts that might not be needed for the implementation of the project.

## Step 2: Deploying Your Django Project ##
You can either host your local Django project either through Heroku, or through Digital Ocean. The instructions provided are taken from COMET's DevOps workshop headed by Mr. Mitchel Cabuloy. 

### Step 2.a: Hosting in Heroku ###

https://github.com/mixxorz/deploy-workshop/blob/master/notes/1-hello-12-factor-django.md

For deploying into Heroku, you can just follow the instructions under "Deploying your app" onward. You can also make use the rest of the guide for in case you have any basic questions about starting up your first Django project.

### Step 2.b: Hosting in Digital Ocean ###

https://github.com/mixxorz/deploy-workshop/blob/master/notes/2-deploying-your-very-own-mini-heroku.md

This guide is not restricted to Digital Ocean as it also applies to all Linux-based web servers such as Amazon Web Services. The reason why we setup the initial Django project through Digital Ocean and not through Heroku, is that so we would be able to deploy a remote database for storing all of the data sets required by the project, as Digital Ocean is more flexible in terms of scalability, as well as to create an "always-on" environment for our web scrapers to run in. 

## Step 3: Setting up a remote MySQL Database in Digital Ocean ##

### Step 3.1: Installing MySQL in Ubuntu 16.04 ###

https://www.digitalocean.com/community/tutorials/how-to-install-the-latest-mysql-on-ubuntu-16-04

### Step 3.2: Creating a User and Granting Admin Privileges ###

https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql

This is done so you would be able to remotely access the online MySQL database from your machine's MySQL Workbench with the proper credentials.

### Step 3.3: Creating a Database in Your Remote MySQL Server ###

https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial

This is a tutorial for basic MySQL commands performed through console. This step is optional and you can just create a database once you are able to connect to your remote MySQL Server through Workbench.

### Step 3.4: Connecting to Your Remote MySQL Server Through Workbench ###

1. From Workbench, Add MySQL Connection -> Enter Connection Name (anything you want)
2. Change Connection Method to Standard TCP/IP over SSH
3. Change SSH Hostname to host address created in Step 2.b (Example: 139.162.8.21)
4. Change SSH Username to the user created in Step 2.b
5. Set SSH User Password -> Store in vault
6. Leave "MySQL Hostname" and "MySQl Server Port" to their default values, "127.0.0.1" and "3306" respectively
7. Change Username to the created user in Step 3.2
8. Set MySQL User Password -> Store in vault
9. Set the Default Schema to the created schema/database in Step 3.3 (this step is optional as well)
10. Test the Connection -> OK

You can now access and perform commands to your remote MySQL server through Workbench. If you have skipped creating a database in Step 3.3, you can just run the MySQL Script "aegis-mysql-script.sql" in the "database" folder of this repository in order to initialize the project's database.

## Step 4: Link your Django Project to your MySQL Database ##

https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04

This is another guide with the complete process of setting up a Django project along with MySQL. You can just follow the instructions under "Configure the Django Database Setting" onward for setting up MySQL as the main database of your Django project.

## Step 5: Setting up Web Scrapers ##

https://www.analyticsvidhya.com/blog/2015/10/beginner-guide-web-scraping-beautiful-soup-python/

Beginner’s guide to Web Scraping in Python (using BeautifulSoup). Learn how to web scrape in Python with the help of the guide above. Then manually find the relevant data from the HTML code of the PHIVOLCS website (http://www.phivolcs.dost.gov.ph/html/update_SOEPD/EQLatest.html) to be able to create a web scraper that would be used to extract said data.

## Step 6: Linking Collected Data from Web Scrapers to MySQL Database ##

Create a python script which would extract the data collected by the web scrapers and upload them to the remote MySQL database.


