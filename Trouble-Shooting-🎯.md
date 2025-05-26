## 🎨 색 인식 관련 

### 📌 색 인식이 조금만 되어도 멈추면서 AGV가 너무 빨리 멈춰버린다.
해결 중... 🥲


## 📞 MQTT 통신 관련 

### 📌 AVG 내부의 동작 프로세스를 종료시켜도 GUI 에서 수동 조작 버튼을 누르면 계속 동작
- 프로그램 종료가 될 때 AGV에서 구독하고 있는 MQTT 토픽을 unsubscribe을 해줘야 프로그램을 종료했을 때 완전히 움직임 명령을 받지 않았다.
- 프로그램을 종료해도 계속 토픽을 구독하고 있었던 이유는 2가지이다.

1. 자동 움직임 무한 루프 쓰레드가 daemon이 아니어서 메인 쓰레드가 끝나도 백그라운드에 계속 살아 있었다.

```py
# 기존 코드
threading.Thread(target=auto_motion_loop, daemon=False).start()

#수정 코드
threading.Thread(target=auto_motion_loop, daemon=**True**).start()
```

2. 구독 취소 (unsubscribe) 를 안하고 이벤트 종료 명시를 안했다.
```py
client.unsubscribe(COMMAND_TOPIC) # 구독 취소
exit_event.set() # 이벤트 종료 표시
```

## 🤖 AGV 관련
### 📌 AGV의 메인 코드가 AGV 로봇을 부팅시켰을 때 바로 시작되지 않고, 설정하려고 하니 매우 어려웠다.
해결 중... 🥲

### 📌 AGV의 라인 트레이싱이 안된다...
해결 중... 🥲

## 🦾 Raspberry Pi 관련
### 📌 GUI 프로그램과 AGV 동작 프로그램을, 하드웨어를 부팅 시켰을 때 자동 실행시키고 싶어요!
```
sudo chmod +x /home/pi/AGVengers/pjt/mainwindow.py (mainwindow.py 경로)


# /etc/systemd/system/agvengers.service 파일 생성 후 밑에 내용 적기
[Unit]
Description=AGVengers GUI
After=graphical.target

[Service]
User=pi
Environment=DISPLAY=:0
ExecStart=/usr/bin/python3 /home/pi/AGVengers/pjt/mainwindow.py
Restart=on-failure

[Install]
WantedBy=graphical.target


# 서비스 등록 및 활성화
sudo systemctl daemon-reload
sudo systemctl enable agvengers.service
sudo systemctl start agvengers.service   # 지금 바로 실행해 보고 싶다면

# 재부팅 후 확인 
sudo reboot

```


## 🖌️ UI 관련

### 📌 Raspberry Pi에서 자동으로 실행시킨 GUI 프로그램이 밑이 짤려서 나온다.
- 위의 작업 표시줄을 다음과 같이 없애면 된다.

```
sudo vi /home/pi(아니면 사용자 이름)/.config/wf-panel-pi.ini

# 맨 밑에 다음 문구 추가
autohide=true
autohide_duration=500
```

