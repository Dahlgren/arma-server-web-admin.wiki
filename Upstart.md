````
# arma-server-web-admin.conf

description "ArmA Server Web Admin"

start on started networking
stop on runlevel [016]

setuid <username>

script

  mkdir -p <arma directory>
  cd <arma directory>

  node <server application directory>/app.js
end script

respawn