***
# 1. root 계정 비밀번호 초기화
``` sudo passwd root ```
***
# 2. apt update
``` sudo apt update ```
***
# 3. apt upgrade
``` sudo apt upgrade ```
***
# 4. 서버 초기 세팅 (필요한 프로그램 설치)
### 자바 설치
``` sudo apt install openjdk-17-jdk-headless ```

### ca인증서, crul,gnupg-agent, ifconfig, 방화벽
``` apt-get -y install apt-transport-https ca-certificates curl gnupg-agent software-properties-common net-tools ufw ```

### 방화벽 8080 포트 열기
``` sudo ufw allow 8080 ```

### CA-인증서 수동으로 세팅
``` 
echo "-----BEGIN CERTIFICATE-----
MIIEejCCA2KgAwIBAgIIeEwziuE8TZcwDQYJKoZIhvcNAQELBQAwOTELMAkGA1UE
BhMCS1IxEDAOBgNVBAoTB1NvbWFuc2ExGDAWBgNVBAMTD1NvbWFuc2EgUm9vdCBD
QTAeFw0yNDA5MjgwMDQ4MjdaFw0yNDEyMjcwMDQ4MjZaMBkxFzAVBgNVBAMTDnBr
Zy5qZW5raW5zLmlvMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAouCb
4T0hOJ96y+rw8H1BuQHPfZGlH03GQGJAcPtwVDf/htdJ8hTYQzfCfzNvM4dcGvLS
YZgq3v41ggnXKGBEU2fdIyUUavMC9Ue+kndmHt7G15szCRGd/mREwc7+E16M17Yz
Xsjo2PuzxxM+ZdeOHb3Wskb07THcgTSymf3yCMt6q0gfviknlSg8Ha7QVxNp75w7
P2Mi2EO43Zv/ovjVqnKmhBK7T+7AZdP3kxFys2ynkbFn8AWSidEGdVcMh7mkFoD4
iPCqtsM/Ct0e+7X0oEsxPsI7KrBNMBUIiA2tuyeUZJS19gmz6xLhKm3POR++9D19
2kTnbIXcoHKDtbGmdwIDAQABo4IBpDCCAaAwDgYDVR0PAQH/BAQDAgWgMB0GA1Ud
JQQWMBQGCCsGAQUFBwMBBggrBgEFBQcDAjAMBgNVHRMBAf8EAjAAMB0GA1UdDgQW
BBTAgtE7W+14f2nB466wPZCr1CwuEDAfBgNVHSMEGDAWgBSygyxQc+mQos1s6MIt
YCXuoWRlRjAZBgNVHREEEjAQgg5wa2cuamVua2lucy5pbzCCAQQGCisGAQQB1nkC
BAIEgfUEgfIA8AB2ABmYEHEJ8NZSLjCA0p4/ZLuDbijM+Q9Sju7fzko/FrTKAAAB
kjZPRb4AAAQDAEcwRQIhAOmX7mkEaohYfkB+Z5ouIJM9kk1WpOYPlQtWO4LNYKTJ
AiBrZmH+VsWa3d/80V6NyxAGuhycaULoV8voKDPL7FW++wB2AHb/iD8KtvuVUcJh
zPWHujS0pM27KdxoQgqf5mdMWjp0AAABkjZPTcMAAAQDAEcwRQIhAJYzUwDWq/VJ
/XOmvoM1NCM7LrketmbfIhyLy4R7c53zAiAOak/Z0ilVGmuETP3Zq9l++MT5xJq0
YR3mutpR6+M6UTANBgkqhkiG9w0BAQsFAAOCAQEAjr7a+0hg6yGl0h4+IdL10IPq
t/fovu5wGq49dvq518tsWnMAYBbQ9vtqGvHIgimAvAkjKNeRg3ptPgS4UfRU3pdp
zd5AQilEePRXkzGyg0vAeJNEjGue6hzxn6bv4oArEMlZh4rn1NnO6Pphs7v9o5vL
gDbLqKR2EP9ZF7q4W4QIuMNwNSqdTM4YDvJf0D4SBVXnuwTDPI1WF4odZp3bejvE
z3hAjY5GQP2wW6gpwzktLR4Ay8qSpQt4S8bJCaYxVzatuVwl8Bx+ySoyaApwAB5Q
+KfoK1WD0+01QFXMhCMuQDXaI/8hmToAT89VJM8QdLBTCrTlOKyjPSh2uFg4iA==
-----END CERTIFICATE-----
 1 s:C = KR, O = Somansa, CN = Somansa Root CA
   i:C = KR, O = Somansa, CN = Somansa Root CA
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Jan 15 04:42:53 2018 GMT; NotAfter: Jul 10 04:42:53 2049 GMT
-----BEGIN CERTIFICATE-----
MIIDQjCCAiqgAwIBAgIBATANBgkqhkiG9w0BAQsFADA5MQswCQYDVQQGEwJLUjEQ
MA4GA1UEChMHU29tYW5zYTEYMBYGA1UEAxMPU29tYW5zYSBSb290IENBMB4XDTE4
MDExNTA0NDI1M1oXDTQ5MDcxMDA0NDI1M1owOTELMAkGA1UEBhMCS1IxEDAOBgNV
BAoTB1NvbWFuc2ExGDAWBgNVBAMTD1NvbWFuc2EgUm9vdCBDQTCCASIwDQYJKoZI
hvcNAQEBBQADggEPADCCAQoCggEBAN03qAXFQvavo+OgtxCAA2f8mD5TzCSp55wu
Bszaj2aiKjxE8WUfe0d4OtogZhpVJPxW0GWknyJAW3R2guWJ6mzTjtCSjkE3LsEi
QT4Vf9LVTtDtA+ZjWk/7tqKUb6SFJi0+tCmn2IhbANpVtqwTJ5vOjiY2LfwTj0FZ
NXPp+QNUEF+1btX+vAhnJnvagD0ADyChvihuqo1wn32Ril/hbaa9QcSWoMxxgL7g
JZ3XH9+70WrnAnpUW5NLG4WUUYHfMVagQyT8GMm0OEH4+Ydbh2SBgGCh80GOz3fF
ljFTG0IZ945xYSS7Ul+pfUGHCUcOhstruRQNtrN1LSoQSGEXezECAwEAAaNVMFMw
EgYDVR0TAQH/BAgwBgEB/wIBADAdBgNVHQ4EFgQUsoMsUHPpkKLNbOjCLWAl7qFk
ZUYwCwYDVR0PBAQDAgEGMBEGCWCGSAGG+EIBAQQEAwIABzANBgkqhkiG9w0BAQsF
AAOCAQEAo4wvBrQc+1nhX2GF490z3nrvR2VgAHQ04d5NIzStDnugD0+ORf9qAKeJ
qxM1D9CAPMhArcLMiXI2ZeCNGV88Kz+ALCe69My3uo0x4hKPHg0HLjE701QfEQ/a
wKF+9NoNlqyxOddBn4osL2B+O1U4ViSNLuHWG66/ukh/ojVuwZXFFCvrokB67kAf
MKzxHnSW91gFgX8Xv6d819SFBQ4fWpD9M7LVPT0GrF7oj/TlaTr7pyTwbofXZWn8
4D6RPeDwQlRe6VpiZekdAZx/0c2pD17MH7L1of0F2OfOgi9w763rK8APl3J/qZ8M
chEPj5fIROi15OqRKcDo7kXWv50nkg==
-----END CERTIFICATE-----" | sudo tee /usr/local/share/ca-certificates/jenkins.crt 
```

### ca-certificates 재설치
``` sudo apt install --reinstall ca-certificates ```

### jenkins Debian 패키지 저장소 키 추가 
```   
    sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
    https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key 
```

### jenkins apt 저장소 항목 추가
``` 
    echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
    https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
    /etc/apt/sources.list.d/jenkins.list > /dev/null 
```

### jenkins 받고 apt-key 추가
``` wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo apt-key add - ```

``` sudo apt update ```

### jenkins 설치
``` sudo apt install jenkins ```

### jenkins 실행
``` sudo /etc/init.d/jenkins start ```

### 브라우저에서 localhost:8080 으로 jenkins 접속 확인

### jenkins 초기 비밀번호 확인하여 입력
``` sudo more /var/lib/jenkins/secrets/initialAdminPassword ```
***


