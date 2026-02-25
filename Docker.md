# Docker

## 1. EC2 Ubuntu 20.04에 Docker 설치

```sh
# 패키지 다운로드
ubuntu $ sudo apt-get update
ubuntu $ sudo apt-get install ca-certificates curl gnupg

# Docker 공식 GPG 키 추가
ubuntu $ sudo mkdir -m 0755 -p /etc/apt/keyrings
ubuntu $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Docker Repository 설치
ubuntu $ echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 다시 업데이트
ubuntu $ sudo apt-get update

# Docker 설치
ubuntu $ sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 2. Dockerfile Test

```sh
# docker group이 없다면
ubuntu $ sudo groupadd docker

# docker group에 추가
ubuntu $ sudo usermod -aG docker $USER

# 도커 재시작
ubuntu $ sudo service docker restart

# 위에도 안될 시 재시작
ubuntu $ newgrp docker

# 명령어 확인
ubuntu $ docker ps

# Dockerfile 생성 후 
ubuntu $ docker build -t myweb .
ubuntu $ docker run -d -p 8000:8000 --name blog myweb
```

## 3. Docker-compose

```sh
# 설치
ubuntu $ sudo apt install docker-compose

# docker-compose.yml 작성 후 ( -d : 백그라운드, --build : 이미지 빌드 ) 컨테이너 생성
ubuntu $ docker-compose up -d --build
```

## 4. 모든 이미지, 컨테이너 삭제

```sh
ubuntu $ docker stop $(docker ps -a -q) # 중지
ubuntu $ docker rm $(docker ps -a -q) # 컨테이너 제거
ubuntu $ docker rmi -f $(docker images -q) # 이미지 제거
```