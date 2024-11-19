***
# WINDOW VERSION 확인
### WSL2는 윈도우 10버전 1903의 빌드 18362 이상에서만 사용 가능
***
# 1.  WSL 활성화
### DISM으로 WSL 관련 기능 활성화
``` dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart ```

### DISM으로 VirtualMachinePlatform 기능 활성화
``` dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart ```
***
# 2. PC 재부팅
***
# 3. WSL2 사용하여 윈도우 하위 리눅스 설치 
### WSL2 설치
```
Window PowerShell 관리자모드 실행
wsl --install
wsl --set-default-version 2
```
***
# 4. 윈도우용 리눅스 커널 설치
``` https://wslstorestorage.blob.core.windows.net/wlsblob/wsl_update_x64.msi ```
***
# 5. wsl 활용하여 ubuntu 설치
###  설치 가능한 os 확인
``` wsl -l -o ```

### OS 설치
``` wsl --install <NAME> ```

### 설치되어있는 OS 확인
``` wsl -l -v ```

### wsl 실행
``` wsl -d <NAME> ```

### 실행중인 OS 중지
```
wsl -t <NAME>
ex) wsl -t Ubuntu
```
### wsl 설치한 OS 제거
``` wsl --unregister <NAME> ```
***
