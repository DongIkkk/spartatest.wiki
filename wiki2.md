## 간헐적으로 서버 연결 거부 발생 문제
**1. 문제**
 - 입력한 이미지를 detect 처리하는 과정에서 이따금씩 localhost 연결이 끊어지는 문제

![localhost](https://user-images.githubusercontent.com/110454344/197088479-765b62e9-6d91-438a-adf0-5ca3d0925be1.png)

**2. 해결**
 - 처리시간이 길어 시간지연 문제가 아닐까해서 timesleep을 써보았지만 해결되지 않음 

![20221020문제2 png](https://user-images.githubusercontent.com/110454344/197088787-8cc93577-8638-4a20-af9c-a3e19792cb7c.jpg)

 - 장고 내부의 파일이 바뀌어 리로드 한다는 메시지가 출력되면서 서버가 잠시 끊긴다는 것을 확인

 - 장고 내부의 파일이 바뀌어도 리로드하지 않는다는 --noreload 명령어

```
python manage.py runserver --noreload
```

  - noreload 와 함께서버를 실행하여 서버연결이 끊어지는 오류를 해결
