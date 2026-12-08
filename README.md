# Devops-all-tools-notes-
Devops all toopls notes in one repo 
-------------------------------------------------
# Shell-scripting

# Day01
# ---- hello.sh -----

#!/bin/bash

#This is script for Shrikant 

echo " shrikant: Hii i am friends "

echo " shrikant: this is my frist shell scripting "

echo " shrikant: thx , for the sapot "

# Day02
# --- check_if_else.sh ----

#!/bin/bash 

<< disclaimer 
This is just for Infotainment purpose
disclaimer

#This is function definition

function is_loyal() {
read -p " $1 is my friend: " loyal 
read -p " $1 is goodboy %" goodboy
if [[ $loyal == "best friend" ]];
then
        echo "$1 is loyal friend"
elif [[ $goodboy -ge 100 ]];
then
        echo "$1 is loyal"
else
        echo "$1 is not loyal friend"
fi
}

#This is function call
is_loyal "tom"

# ----- create_user.sh ------

#!/bin/bash

read -p "Enter username: " username 

echo "you entered $username"

sudo useradd -m $username 

echo "Naw User added"

# ------ forloop.sh ------
#!/bin/bash

#This is for and while loops

<< comment
1 is argument 1 which is folder name
2 is start range
3 is end range

comment

for ((num=$2 ; num<=$3; num++))   
do

    mkdir "$1$num"

done 

# ------- variables.sh ------

#!/bin/bash

#This is varibles file 

<< comment
anything 
written
here will not be execute
comment

name="ajay"

echo "Name is $name, and date is $(date)"

echo "enter the name:"

read username

echo "You entered $username"


echo "The characters in $0 are: $1 $2"

# -------- while_loop.sh ------

#!/bin/bash

num=0

while [[ $num -le 10 ]]
do

        echo "$num"
        num=$((num+2)) 
done

# Day03

# ---- deploy_django_app.sh --- 

#!/bin/bash

<< task
Deploy a Django app
and handle the code for errors
task

code_clone() {
        echo "Cloning the Django app..."
        git clone https://github.com/LondheShubham153/django-notes-app.git
}

install_requirements() {
        echo "Installing dependencies"
        sudo apt-get install docker.io nginx -y docker-compose -y 
} 

required_restarts() { 
        sudo chown $USER /var/run/docker.sock
        #sudo systemctl enable docker
        #sudo systemctl enable nginx
        #sudo systemctl restart docker
}

deploy() {
        docker build -t notes-app .
        #docker run -d -p 8000:8000 notes-app:latest 
        docker-compose up -d 
}

echo "********** DEPLOYMENT DONE **********"
if ! code_clone; then 
        echo "the code directory already exists"
        cd django-notes-app
fi

if ! install_requirements; then
        echo "Installation failed"
        exit 
fi
if ! required_restarts; then
        echo "System fault identified"
        exit 1
fi
if ! deploy; then
        echo "Deployment failed, mailing the admin"
        # sendmail
        exit 1
fi

echo "********** DEPLOYMENT DONE **********"

# ------ error_handle.sh ------

#!/bin/bash

create_directory() {
        mkdir demo
}

if ! create_directory; then

        echo "The code is beingn exited as the directory already exists"
        exit 1

fi

echo "this should not work beacuse the code is interrupted"

# Day04
