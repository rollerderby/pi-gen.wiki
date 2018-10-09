As this does require a fair amount of CPU, RAM, and IOPS, the fastest way (for me) ended up being building a local VM on my desktop machine (16 core, 32gb RAM, SSD) and using that VM to build piscore.

# VM Setup

* 4 Cores
* 8GB RAM
* 80GB HDD

Install Debian 9.5 and install git (and probably vim, and anything else you need), then clone the repo and run 'setup.sh' which SHOULD install all the rest of the required packages.

# Building the Image (First time)

Run setup.sh and wait. That will build EVERYTHING, and you'll come back and mess with it later.
