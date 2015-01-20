Basic Guide to deployment:  

In webfaction control panel under https://my.webfaction.com/applications add new application:  
---name something easy to remember  
---pick django, and under options pick your version  
---click save  
Add another application:   
---call it: static_app
---static  
---static only  
---save  


Under https://my.webfaction.com/websites click add new website:  
---pick add new website:   
---name it something easy, only really matters for error logging  
---add the domains you'd like to do (you should already have pointed your domain's dns servers at webfaction's)  
---add the applications you just created  


Under https://my.webfaction.com/databases add new database:  
---choose postgreSQL  
---name it something easy to remember (you'll use this later)  
---pick a username and password (something unique, this will be on the server in plain text)  
---click save  


Log into your server using _username_.webfactional.com    
cd into webapps and git init in the main directory.   
if you haven't already: $ ssh-keygen and make a new key pair  
$ vim ~/.ssh/id_rsa.pub and copy that key.  
In github.com, click the plus on the upper right of any screen (when logged in) and add that key to the list of public keys  
now (in you app's directory with manage.py) go ahead and delete everything and $ git init  
git pull from your github repo  


In settings you'll change:  
* allowed hosts to include your website
* add a different secret key
* set up your database to be like this:  
ADMINS = (  
        ('John Evans', 'evans.johnphilip@gmail.com'),  
)   
  
# Database  
# https://docs.djangoproject.com/en/1.7/ref/settings/#databases  
  
DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  
        'NAME': 'some name',  
        'USER': 'some user',  
        'PASSWORD': 'some pass',  
    }   
}  



