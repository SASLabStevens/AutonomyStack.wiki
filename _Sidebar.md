## docker setup for running Ubuntu and ROS

- [configure](https://gitlab.com/voxl-public/voxl-docker-images/roskinetic-docker) the docker support on voxl: `voxl-configure-docker-support.sh` be mindful of the command available on your platform. (it cab be run in w/ and w/o bash)

- running docker + mounting the VOXL's Yocto home directory inside the docker image at ~/yoctohome/

```
docker run -it --rm --privileged --net=host --name roskinetic -v /home/root:/root/yoctohome/:rw -w /root/ roskinetic-xenial:v1.0 /bin/bash
``` 
or 

```
voxl-docker -i roskinetic-xenial:v1.0
```
for the details of `voxl-docker`, check out [voxl-docker.sh](https://gitlab.com/voxl-public/support/voxl-docker/-/blob/master/files/voxl-docker.sh) in the [voxl-docker repo](https://gitlab.com/voxl-public/support/voxl-docker).