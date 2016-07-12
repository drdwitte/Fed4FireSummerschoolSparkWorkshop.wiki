#Instructions Spark Workshop

We have a list of linux VMs on the Virtual Wall, one per participant:

| ID        | pass           | ssh  |
| ------------- |:-------------:| -----:|
| 1 | GL4wbvmE |		ssh mmlab@193.190.127.168 |
| 2 | I9Ndnw92 |		ssh mmlab@193.190.127.169 |
| 3 | r2P6O1h1 |		ssh mmlab@193.190.127.172 |		
| 4 | rdUVR7ZQ |		ssh mmlab@193.190.127.173 |
| 5 | O9k75FMv |		ssh mmlab@193.190.127.174 |
| 6 | tZX7ClgX |		ssh mmlab@193.190.127.176 |	
| 7 | fsxf9ZJ2 |		ssh mmlab@193.190.127.177 |
| 8 | 4arythE3 |		ssh mmlab@193.190.127.178 |

In each of the VMs we have installed docker and installed the following docker container:

* `sudo docker run -d --name spark --user root -v /mnt:/data -e GRANT_SUDO=yes -p 8888:8888 -p 4040:4040 jupyter/all-spark-notebook`