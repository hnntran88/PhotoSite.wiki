# 1) Intro and Purpose:
**Project**: Deploy Rails application using Docker on an Ubuntu EC2 server <br>
**Youtube URL**: [https://youtu.be/TtdcAl6e8Nw](https://youtu.be/TtdcAl6e8Nw) <br>
**Docker Container**: <br>
* Install docker
* Using git clone to pull the application from GitHub
* Building the docker image
 * Create the Dockerfile
 * Create an empty Gemfile.lock to build our Dockerfile
 * Provide an entrypoint script: entrypoint.sh
 * Build project using Docker compose

# 2) Demonstration:
## Using git to clone the rails application on GitHub
<img src="https://i.ibb.co/fYHvpdX/Screen-Shot-2020-03-03-at-2-52-31-AM.png" alt="Screen-Shot-2020-03-03-at-2-52-31-AM" border="0">

## Docker application into image
<img src="https://i.ibb.co/nbpz4Vd/Screen-Shot-2020-03-03-at-2-13-17-AM.png" alt="Screen-Shot-2020-03-03-at-2-13-17-AM" border="0">

## Using docker to deploy the application
<img src="https://i.ibb.co/qp0bSSg/Screen-Shot-2020-03-03-at-2-09-03-AM.png" alt="Screen-Shot-2020-03-03-at-2-09-03-AM" border="0">

# 3) Issue:
## Bad connection to Postgresql
<img src="https://i.ibb.co/zf2VQvS/Screen-Shot-2020-03-03-at-12-02-40-AM.png" alt="Screen-Shot-2020-03-03-at-12-02-40-AM" border="0">

## Unable to create the database
<img src="https://i.ibb.co/pQPBH6H/Screen-Shot-2020-03-03-at-12-08-05-AM.png" alt="Screen-Shot-2020-03-03-at-12-08-05-AM" border="0">

# 4) Youtube URL:
[https://youtu.be/TtdcAl6e8Nw](https://youtu.be/TtdcAl6e8Nw)

# 5) Special ISSUE 1:
* Using CLI command to export EC2 instance to S3 bucket list.
* We need a JSON file that contains the required information to run the export command.
* Cost: depend on size of data and access frequency.

# 6) Special ISSUE 2:
* With Elastic IPs, we can allocate an IP address and assign to an instance.
* Set up a site and update DNS A Records to point to the Elastic IPs.
* Cost: free but Amazon will charge for each EIP that we reserve and do not use, or we remap an EIP more than 100 times per month.