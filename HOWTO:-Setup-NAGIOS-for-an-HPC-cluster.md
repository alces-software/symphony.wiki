# Setting up Nagios
This guide will walk through the basic steps of setting up Nagios on a RHEL6 based system. By its nature, Nagios will need customising for your particular hardware, but these instructions should give you the steps you need to create a new environment. 

## Assumptions

* You have already installed a Linux instance that you want to run Nagios itself on (including the web GUI). 
* You have one or more machines that you want to monitor (via the Nagios NRPE agent)
* The machines can all communicate together on a network. 

## Installing the software


