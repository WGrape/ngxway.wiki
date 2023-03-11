# 1. About Docker Desktop for Mac

## (1) Exit code 152

```bash
rm -rf ~/Library/Containers/com.docker.*

vi ~/Library/Group\ Containers/group.com.docker/settings.json
```

find ```"filesharingDirectories"``` and replace it ```"filesharingDirectories": []```



# 2. About ApacheBenchmark Tool

## (1) How to install ab

### For Mac

```bash
brew install httpd
```

### For CentOS

```bash
yum install -y httpd-tools
```

### For Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install apache2-utils
```

