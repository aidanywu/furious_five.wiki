# Hardware and Frequency: 

Hardware: AWS EC2

Frequency: Updates once per week compiling the changes we made that week, website will be running 24/7

***
# Deployment Plan

Friday Plan:

11:00 PM - All Edits Due

- then, William L deploys

If William can't deploy: Soren, William W, Aiden, Vaishavi

***


# Our Process

We will be deploying during homeroom. If our Deployment Manager knows he's going to be absent the day of deployment, our deployment process would happen at 12 am on Thursday night, and all changes should be finalized before 11 pm. 

As for tasks themselves, we plan to work on at least one issue on our scrum board per week per member (though we hope that everyone will complete 2-3 or more). 


# Steps for updating the website


Go on to https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances

Connect to the instance. It should boot up a command prompt. Then execute the following commands below, making sure to only type the code AFTER THE DOLLAR SIGN (the rest should already be there to the left of where you can type):

***

1.ubuntu@ip-172-31-4-121:~$ cd furious_five/

The next line in the console should read:
ubuntu@ip-172-31-4-121:~/furious_five$

2. git pull: ubuntu@ip-172-31-4-121:~/furious_five$ git pull

3. ubuntu@ip-172-31-4-121:~/furious_five$ source homesite/bin/activate

The next line in the console should read:
(homesite) ubuntu@ip-172-31-4-121:~/furious_five$

4. (homesite) ubuntu@ip-172-31-4-121:~/furious_five$ pip install -r requirements.txt

5. (homesite) ubuntu@ip-172-31-4-121:~/furious_five$ sudo systemctl restart homesite.service

(homesite) ubuntu@ip-172-31-4-121:~/furious_five$





10:48 PM
in place of fire-alarm you will do your folder name ...furious_five

#Nginx Configuration File

server {

    listen 80;

    listen [::]:80;

    server_name idea.nighthawkcodingsociety.com;



    location / {

        include proxy_params;

        proxy_pass http://unix:/home/ubuntu/furious_five/homesite.sock;

    }

}

## Service Configuration File 

[Unit]

Description=Gunicorn instance to serve homesite web project

After=network.target



[Service]

User=ubuntu

Group=www-data

WorkingDirectory=/home/ubuntu/furious_five

Environment="PATH=/home/ubuntu/furious_five/homesite/bin"

ExecStart=/home/ubuntu/furious_five/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app



[Install]

WantedBy=multi-user.target