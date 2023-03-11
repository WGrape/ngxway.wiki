# 1. About Docker Desktop for Mac

## (1) Exit code 152

<img width="550" alt="image" src="https://user-images.githubusercontent.com/35942268/224470338-2270d682-d93d-4b43-9f04-17c5e4054b78.png">

```bash
rm -rf ~/Library/Containers/com.docker.*

vi ~/Library/Group\ Containers/group.com.docker/settings.json
```

you just find ```"filesharingDirectories"``` and replace it ```"filesharingDirectories": []```.

## (2) docker: Error response from daemon: Mounts denied

<img width="748" alt="image" src="https://user-images.githubusercontent.com/35942268/224471074-1ef11c14-1313-4501-987d-873260e673c8.png">

You can configure shared paths from Docker -> Preferences... -> Resources -> File Sharing, as follows.

<img width="881" alt="image" src="https://user-images.githubusercontent.com/35942268/224471109-6e73462a-957e-4b9d-a934-76b6a3c5538d.png">

## (3) docker: Error response from daemon: Ports are not available

Firstly, you should check the port with ```lsof -i:port``` command, if no service using the target port on your machine, you can try to restart docker or system.

```docker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:8000 -> 0.0.0.0:0: listen tcp 0.0.0.0:8000: bind: address already in use.```

## (4) how to enter docker

```bash
docker exec -it ngxwayContainer bsah
```

# 2. About ApacheBenchmark Tool

What is [ab](https://httpd.apache.org/docs/2.4/programs/ab.html) ? It's be used for benchmarking server or something.

## (1) How to install ab

- For Mac

```bash
brew install httpd
```

- For CentOS

```bash
yum install -y httpd-tools
```

- For Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install apache2-utils
```

# 3. About Start errors

## (1) error: volume mount error

If you encounter this error, please have a try [docker: Error response from daemon: Mounts denied](https://github.com/WGrape/ngxway/wiki/Q&A#2-docker-error-response-from-daemon-mounts-denied), if it not work, you can change ```file sharing``` as follows.

<img width="1348" alt="image" src="https://user-images.githubusercontent.com/35942268/224477706-278faf9c-7e06-4c99-b623-506c698d5d46.png">

If you still have problems, it may be due to permission error, try changing to the correct permission group or using another directory.

## (2) error: [internal] load metadata for docker.io/openresty/openresty:1.21.4.1-4-centos7

<img width="1191" alt="image" src="https://user-images.githubusercontent.com/35942268/224477470-93214d61-3c33-432b-a7d0-a7f166eace40.png">

You just run ```rm  ~/.docker/config.json``` and try again.

# 4、About Yum

## (1) Errno 14: HTTP Error 400 - Bad Request

If you encounter this error, you can try to disable the proxy you are using.

<img width="1032" alt="image" src="https://user-images.githubusercontent.com/35942268/224481389-798045a7-58f6-4392-821a-1e44c4d81ae5.png">

If you still have problems, you can try it : https://access.redhat.com/solutions/200153
