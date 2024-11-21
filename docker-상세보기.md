***
# 도커 구성요소
### docker file, docker image, docker container
***
# 도커 설치 방법
### 도커 엔진 설치 이전 충돌하는 모든 패키지 제거
``` for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done ```
### apt 저장소를 사용하여 설치
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
### Docker 패키지 설치
### 최신버전 설치
``` 
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin 
```
### 특정버전 설치 
```
VERSION_STRING=5:27.3.1-1~ubuntu.24.04~noble
sudo apt-get install docker-ce=$VERSION_STRING docker-ce-cli=$VERSION_STRING containerd.io docker-buildx-plugin docker-compose-plugin
```
### 설치 확인
``` sudo docker run hello-world ```
### ~~ wsl 에서 docker pull 받을때 안되는 현상이 있음, 검색해서 확인해보는 중 ~~ 
### wsl 환경보단 docker desktop을 설치해서 일어난 현상 
### docker desktop에서 settings > Resources > WSL integration 에서 Enable integration with additional distors 둘다 활성화 시켜주면 정상동작함

***