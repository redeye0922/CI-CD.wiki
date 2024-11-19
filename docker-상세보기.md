***
# 도커 구성요소
### docker file, docker image, docker container
***
### 도커 엔진 설치 이전 충돌하는 모든 패키지 제거
``` for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done ```
### 
***