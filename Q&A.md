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

You can configure shared paths from Docker -> Preferences... -> Resources -> File Sharing, as following.

<img width="881" alt="image" src="https://user-images.githubusercontent.com/35942268/224471109-6e73462a-957e-4b9d-a934-76b6a3c5538d.png">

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

