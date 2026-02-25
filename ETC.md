# ETC

> 개발 시 참고 사항

## 1. 출처 표시

```sh
* 크롤링
크롤링 시 해당 페이지의 robots.txt 확인 후 작업을 추천드립니다.
```

## 2. HTTPS 설정

> [가비아 SSH 참고 사이트](https://velog.io/@leesomyoung/%EA%B0%80%EB%B9%84%EC%95%84-%EC%9C%A0%EB%A3%8C-SSL-%ED%98%B8%EC%8A%A4%ED%8C%85-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)

```sh
* 개인 프로젝트 시 사용 : Let's encrypt
# 업데이트
User $ sudo apt-get update 

# certbot 설치
User $ sudo apt-get install python3-certbot-nginx 

# 도메인 연결
User $ sudo certbot --nginx -d [도메인 입력] # 도메인 추가 시 -d 추가 ex) -d www.~ -d ~

* 상용 서비스 시 사용 : AWS certification
```