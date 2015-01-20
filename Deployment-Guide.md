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
* turn off debug and template debug
* set up your database to be like this:  


ADMINS = (  
        ('John Evans', 'evans.johnphilip@gmail.com'),  
)   

  
DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.postgresql_psycopg2',  
        'NAME': 'some name',  
        'USER': 'some user',  
        'PASSWORD': 'some pass',  
    }   
}  


Scroll down to where you define your static information like this example (note, unipath has been installed to make path names easier (pip install unipath):  


STATIC_URL = 'http://johnevans.bio/static/'  
MEDIA_URL = 'http://johnevans.bio/static/media/'  
  
MEDIA_ROOT = BASE_DIR.ancestor(2).child('static_media','media')  
STATIC_ROOT = BASE_DIR.ancestor(2).child('static_media')  
  
STATICFILES_DIRS = (  
    os.path.join(BASE_DIR, 'static'),  
    )  
  

Check your wsgi.py that it is pointing to the correct settings file.  

cd out to your base directory (one with manage.py)  
go ahead and $ python2.7 manage.py collectstatic
check the path to make sure it is installing in the directory that is named: static_app, otherwise go back into your settings and change the path on STATIC_ROOT to point to static_app  

$ python2.7 manage.py syncdb  
create a new user and password  


cd out to where apache2 directory is located
$ cd apache2
$ cd conf
$ vim httpd.conf

This will be a little tricky.  You'll need to change all of the paths to resemble the paths of your new webapp, this may not be nessesary, depending on the complexity of your layout.  but if you wsgi.py or manage.py files are now in different locations, you'll need to change every possible path to resemble this.

cd back out to the directory with apache2 then:  
$ ./apache2/bin/restart  

with luck your site will start.

Common problems usually are related to problems in the httpd.conf file, or if there is no static media being served then you'll need to change the paths in your settings file under STATIC_ROOT or MEDIA_ROOT.   

If there are errors you can check in:  
$ cd ~/logs/user  
$ ls   
look for the error _your app_ .log file and vim into it, make sure you scroll down to the bottom for traceback.


sources:  
http://docs.webfaction.com/software/django/config.html  
https://community.webfaction.com/questions/10239/django-media_urlmedia_root-settings  
http://michal.karzynski.pl/blog/2013/09/14/django-in-virtualenv-on-webfactions-apache-with-mod-wsgi/  
https://community.webfaction.com/questions/4253/simple-virtualenv-usage-with-django  




