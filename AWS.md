# AWS

## 1. 용량 관련 명령어

```sh
# 용량 확인
ubuntu $ df -h

# 현재 폴더 내 파일 용량 확인
ubuntu $ du -hs *

# apt 캐시 삭제
ubuntu $ sudo apt-get clean

# 오래된 커널 삭제 ( --purge : 설정 파일 함께 삭제 )
ubuntu $ sudo apt autoremove --purge

# 오류 발생 시 참고
ubuntu $ apt-get -f install

# snap 사용하지 않는 경우
ubuntu $ sudo apt autoremove --purge snapd
```