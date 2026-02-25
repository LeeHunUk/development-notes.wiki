# Linux

# 1. Tmux

> 하나의 터미널에서 다중의 여러 터미널을 분할하여 사용할 수 있게 해주는 도구

```
# 세션 생성
ubuntu $ tmux new -s <session_name>

# 세션 접근
ubuntu $ tmux attach -t <session_name>

# 세션 조회
ubuntu $ tmux ls

# 세션 나가기 & 종료
ctrl + B + D & ctrl + b &

# 세션 강제 종료
ubuntu $ tmux kill-session -t <session_name>
```