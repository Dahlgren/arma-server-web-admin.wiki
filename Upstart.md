````
# arma3-server-management.conf

description "ArmA3 Server Management"

start on started networking
stop on runlevel [016]

setuid <username>

script

  mkdir -p <arma directory>
  cd <arma directory>

  node <server application directory>/app.js
end script

respawn