***
# 필요성
## 프로그램 개발환경의 다양성/복잡성이 높아지면서 테스트 환경 구축의 어려움 발생
## 동일한 테스트 환경을 구축하는 것을 목적으로
## CI/CD 환경 구축 및 동일한 개발 환경 제공 방법을 생각해 보았다
### 1. Docker 활용하여 개발환경 통일화
### 2. jenkins 연결하여 CI/CD 파이프라인 구성
## 이를 통해 동일한 조건의 테스트 환경을 제공 할 수 있다.
## 공통 업무에 활용하면 개별적으로 테스트 환경을 구축하는 시간을 줄일 수 있다.
***
# 하려고 하는 일
## 로컬 환경에 Docker, jenkins 설치 하여 CI/CD 파이프라인 구성을 해보고자 한다.
***
# 환경 만들기
### 대부분의 운영환경은 리눅스로 되어있어 테스트 또한 운영환경과 최대한 비슷한 환경에 테스트를 진행해야 오차를 줄일 수 있다
***
## 1. 로컬환경에서 리눅스 사용하기
### 1) [Window wsl 사용하기](https://github.com/redeye0922/CI-CD/wiki/1.-Window-wsl-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
### 2) [ubuntu 서버에 docker 설치](https://github.com/redeye0922/CI-CD/wiki/2.-ubuntu-%EC%84%9C%EB%B2%84%EC%97%90-docker-%EC%84%A4%EC%B9%98)
### 3) [ubuntu 서버에 jenkins 설치](https://github.com/redeye0922/CI-CD/wiki/3.-ubuntu-%EC%84%9C%EB%B2%84%EC%97%90--jenkins-%EC%84%A4%EC%B9%98)
***