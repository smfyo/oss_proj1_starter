# 그림 출처

이 폴더의 그림은 **Luis Zuno (@ansimuz) 의 "Space Ship Shooter Pixel Art Assets"** 가 원본
파일은 원본 그대로이며, 프레임 자르기·확대는 실행 중 코드(`entities.py` 의 `load_frame`)에서 작업 함.

- 작가: Luis Zuno (@ansimuz) — https://ansimuz.com
- 출처: OpenGameArt — https://opengameart.org/node/34210
- 원본 zip: https://opengameart.org/sites/default/files/space_shooter_pack.zip
- 라이선스: **CC0 1.0 (퍼블릭 도메인)** — http://creativecommons.org/publicdomain/zero/1.0/

| 파일 | 원본 위치 | 쓰는 곳 · 잘라 쓰는 칸 `(x, y, 가로, 세로)` × 배율 |
|---|---|---|
| `ship.png` | `spritesheets/ship.png` | 플레이어 — `(32, 0, 16, 24)` × 3 (가운데 정면 프레임) |
| `enemy-small.png` | `spritesheets/enemy-small.png` | 적 — `(0, 0, 16, 16)` × 3 |
| `enemy-medium.png` | `spritesheets/enemy-medium.png` | 적 — `(0, 0, 32, 16)` × 2 |
| `enemy-big.png` | `spritesheets/enemy-big.png` | 적 — `(3, 2, 26, 30)` × 2 (첫 프레임의 그림 부분) |
| `laser-bolts.png` | `spritesheets/laser-bolts.png` | 총알 — `(6, 18, 5, 12)` × 2 (아래 줄 왼쪽, 위로 향하는 볼트) |
| `desert-backgorund-looped.png` | `backgrounds/desert-backgorund-looped.png` | 배경 — 전체 × 2, 아래로 흐르며 반복 (파일 이름의 철자는 원본 그대로) |
| `clouds-transparent.png` | `backgrounds/clouds-transparent.png` | 구름 층 — 전체 × 2, 배경보다 조금 빠르게 흐름 |

원본에 들어 있는 `license.txt` 원문:

```text
Artwork created by Luis Zuno (@ansimuz)

License (CC0) You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission: http://creativecommons.org/publicdomain/zero/1.0/

Get more resources at ansimuz.com, Spread the word!
```

- sounds/shoot.wav, sounds/explosion.wav: Python wave 모듈로 직접 생성한 효과음 (AI 도움으로 스크립트 작성)
