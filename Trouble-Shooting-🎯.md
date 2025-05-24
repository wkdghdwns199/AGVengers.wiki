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

