# security-study

시스템해킹과 리버싱을 중심으로 정보보안을 공부하면서 정리한 기록입니다.
레드팀을 목표로 2026년 11월부터 시작했고, 드림핵 로드맵을 주교재로 삼고 있습니다.

## 학습 노트

| 노트 | 내용 |
| --- | --- |
| [비트와 바이트 오더링](notes/01-bits-and-endianness.md) | MSB/LSB, 부호 비트, 빅·리틀 엔디안, 페이로드에 주소를 넣을 때 주의할 점 |
| [리눅스 기본 명령어](notes/02-linux-basics.md) | curl, 리다이렉션, 파이프, 디렉토리 구조와 보안 관점에서 자주 보는 경로 |
| [리눅스 권한](notes/03-linux-permissions.md) | 유저·그룹, rwx, chown, setuid / setgid / sticky bit와 권한 상승 |
| [Q&A](notes/qna.md) | 공부하다 생긴 질문과 답 |

## 로드맵

전체 계획은 [roadmap.md](roadmap.md)에 있습니다.

```
0단계 기초 체력        ← 지금 여기
1단계 시스템해킹 입문
2단계 심화 + 웹해킹 + 첫 CTF
3단계 실전 · 포트폴리오
```

## 실습 환경

- Mac에서 UTM으로 Ubuntu 24.04 Server 가상머신을 띄워 실습

## 원칙

연습은 워게임, CTF, 내가 만든 환경, 버그바운티 허용 범위 안에서만 합니다.
