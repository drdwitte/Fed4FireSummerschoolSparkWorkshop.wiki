#Instructions Spark Workshop

We have a list of linux VMs on the Virtual Wall, one per participant:

| ID        | pass           | ssh  |
| ------------- |:-------------:| -----:|
| 1 | x |		ssh mmlab@x.y.z.w |
| 2 | x |		ssh mmlab@x.y.z.w |
| 3 | x |		ssh mmlab@x.y.z.w |		
| 4 | x |		ssh mmlab@x.y.z.w |
| 5 | x |		ssh mmlab@x.y.z.w |
| 6 | x |		ssh mmlab@x.y.z.w |	
| 7 | x |		ssh mmlab@x.y.z.w |
| 8 | x |		ssh mmlab@x.y.z.w |

In each of the VMs we have installed docker and installed the following docker container:

* `sudo docker run -d --name spark --user root -v /mnt:/data -e GRANT_SUDO=yes -p 8888:8888 -p 4040:4040 jupyter/all-spark-notebook`
* Note that the previous command can also be run from your personal laptop to have a local Spark environment!

* This container has a shared directory /mnt in the host VM and /data in the container
* The port 8888 for the jupyter notebook is open
* The port 4040 for the Spark UI is also open
* You can access the notebook at http://ip:8888
* The dataset with access logs of the LDF server is in unpacked in `/mnt/ldflogs` (in the container this corresponds to `/data/ldflogs`)
* NOTE: for home users, download the data: `wget https://s3-eu-west-1.amazonaws.com/dieterdwdatasets/access-oct14-jul15.log.zip`

* Download the notebook from this github repo and upload it in the notebook interface
* In the notebook open a terminal (top right: new > terminal)
* Go to `cd /data/ldflogs`
* Change the ownership of the log dataset to the notebook owner: `sudo chown jovyan /data/ldflogs/access-oct14-jul15.log`
* You are all set: Good luck!
