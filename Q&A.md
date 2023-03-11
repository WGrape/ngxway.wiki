## About Docker Desktop for Mac

### Exit code 152

```bash
rm -rf ~/Library/Containers/com.docker.*

vi ~/Library/Group\ Containers/group.com.docker/settings.json
```

find ```"filesharingDirectories"``` and replace it ```"filesharingDirectories": []```



## About ApacheBenchmark Tool

### How to install ab

#### For Mac

```bash
brew install httpd
```

#### For CentOS

```bash
yum install -y httpd-tools
```

#### For Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install apache2-utils
```

