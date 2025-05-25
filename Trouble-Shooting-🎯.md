## 🎨 색 인식 관련 
아직 트러블이 없습니다! 😊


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
- jupyterlab 에서 돌아가는 코드에서 jetbot이 pip install 이 되지 않는 것이라 직접 다운 받아보았다.
- 이 외에도 다른 애들을 설치 받아야 했다. 정리하자면 JetBot 관련 모든 라이브러리를 스스로 받아야 한다 😒 ;;
```
# 1. 홈 디렉토리로 이동
cd ~/JETANK

# 2. JetBot 파이썬 패키지 소스 받기
sudo git clone https://github.com/NVIDIA-AI-IOT/jetbot.git

# 3. 설치
cd jetbot
sudo python3 setup.py install

sudo python3 -m pip install traitlets

sudo python3 -m pip install ipywidgets traitlets torch torchvision numpy PILLOW 

```
jetcam도 필요한데 설치가 안되니까 다시 해줬다.

```
cd ~/JETANK
git clone https://github.com/NVIDIA-AI-IOT/jetcam
cd jetcam
```
아직 안 끝났다. 에러 넘어서 에러...

```
sudo python3 -m pip install pyserial

```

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

