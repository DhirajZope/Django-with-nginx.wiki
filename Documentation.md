# Django with NGINX and GUNICORN

## Install System Requirements.
Install NGINX and other python dependancies on the server(UBUNTU).
`apt-get install python3-pip python3-dev libpq-dev curl nginx -y`

Once all the packages are installed then enable NGINX service using following command.
`systemctl start nginx`
`systemctl enable nginx`

## Install and configure PostrgreSQL on the server.
First you'll need to install postgres client and server on your server. You can do it using following command.
`apt-get install postgresql postgresql-contrib -y`

After the installation you'll need to setup database for the postgreSQL. Run the following command to go to the postgres profile.
`su - postgres`

Then to access postgresql CLI you'll need to run following command and then create a database for your django application.
`psql`

## Create a python virtual environment.

### Upgrade pip3
To upgrade pip run following command.
`pip3 install --upgrade pip`



