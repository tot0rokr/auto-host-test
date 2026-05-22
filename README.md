# boot-noti

부팅 후 **알림을 보내고**, 선택적으로 **스크립트를 실행**한 다음, 정해진 횟수가
지나면 **자기 자신을 자동으로 disable** 하는 systemd oneshot 서비스.

핵심 동작:

1. 부팅 → `multi-user.target` + `network-online.target` 도달 후 1회 실행
2. 카운터(`/var/lib/boot-noti.count`)를 1 증가
3. webhook으로 `🟢 host boot N/MAX starting ...` 알림 전송
4. 카운터가 `MAX`에 도달했으면 `systemctl disable` + 종료 알림
5. payload 스크립트 실행 (있으면) — 여기서 `shutdown`/`reboot` 호출해도 안전

알림과 disable이 **payload보다 먼저** 끝나므로, payload가 즉시 시스템을 내려도
다음 부팅에서 무한 반복되지 않습니다.

---

## 설치

```bash
git clone <this repo> ~/boot-noti      # 또는 그냥 ~/boot-noti 에 풀어둠
cd ~/boot-noti
./install                              # 자동으로 sudo 재실행됨
```

설치되는 것:

| 경로 | 역할 |
|---|---|
| `/usr/local/bin/boot-noti` | wrapper (카운터 + 알림 + disable + payload) |
| `/etc/systemd/system/boot-noti.service` | oneshot unit (multi-user.target 이후 실행) |
| `/etc/boot-noti.conf` | 설정 파일 (없을 때만 생성) |
| `/usr/local/bin/boot-noti-payload` | 사용자 payload (placeholder; 없을 때만 설치) |
| `/var/lib/boot-noti.count` | 실행 횟수 (첫 부팅 때 생성) |

## 설정 — `/etc/boot-noti.conf`

wrapper가 source 하는 shell 스크립트. 주요 변수:

| 변수 | 기본값 | 설명 |
|---|---|---|
| `MAX` | `10` | 이 횟수만큼 실행하고 자동 disable |
| `PAYLOAD` | `/usr/local/bin/boot-noti-payload` | 알림 후 실행할 스크립트. 비우면 알림만 전송 |
| `NOTIFY_CMD` | `noti send` | 알림 명령어. 마지막 인자로 메시지가 전달됨 (e.g. `"curl -d"` 도 가능) |

`noti`가 사용자 `~/.noti.conf`에서 webhook을 읽는 구조라면, install 스크립트가
**호출한 사용자**(`$SUDO_USER`)의 홈 경로로 `NOTI_CONFIG`를 자동 export 합니다.
다른 알림 도구를 쓸 때는 이 줄을 주석 처리하거나 본인 도구의 환경변수로 대체.

## 다른 알림 도구로 바꾸려면

`NOTIFY_CMD`를 메시지를 마지막 인자로 받는 어떤 명령어로든 교체:

```sh
# 예: 그냥 webhook을 curl로
NOTIFY_CMD='curl -sS -X POST -H Content-Type:application/json \
  -d {"text":"$0"} https://example.invalid/hook'
# (이 경우엔 메시지 자리표시자를 처리할 별도 래퍼가 더 깔끔)
```

가장 간단한 패턴은 **메시지를 한 줄로 받는 작은 wrapper 스크립트**를 만들고
`NOTIFY_CMD=/usr/local/bin/my-notify` 처럼 두는 것.

## 운영

```bash
# 재부팅 없이 한 번 테스트
sudo systemctl start boot-noti.service
journalctl -u boot-noti.service -n 30 --no-pager

# 카운터 리셋 (다시 0부터 N회)
sudo rm -f /var/lib/boot-noti.count

# 도중에 멈추기
sudo systemctl disable boot-noti.service

# 완전히 제거
sudo ~/boot-noti/uninstall           # /etc/boot-noti.conf 는 남김
sudo ~/boot-noti/uninstall --purge   # 설정 파일까지 제거
```

## 왜 systemd user service가 아니라 system service?

`payload`가 `sudo` 없이 root 권한이 필요한 일(e.g. shutdown, fsck, 부팅 진단)을
한다는 가정. user service라면 NOPASSWD sudoers + linger를 추가로 설정해야 하는데,
어차피 system unit이면 두 가지 모두 불필요합니다.

부팅 직후 + SSH 접속 가능 시점을 노리고 `After=network-online.target sshd.service`
로 묶었습니다.

## 라이선스

BSD 3-Clause. `LICENSE` 참고.
