
<br /><br />

## 서버 구조 및 디자인패턴
### repository pattern
![image](https://user-images.githubusercontent.com/60090391/143772807-0f745e2e-ecb7-41b0-9e1d-bcad361e52fb.png)

- db model과 db model에 접근하기 위한 logic을 분리하기 위함
- nestjs에서 repository pattern을 적극 권장해서 한 번 써보고 싶었음
- 써보니까 관심사가 분리되어 active record pattern에 비해 좀 더 깔끔하다는 느낌을 받았음.

<br /><br />

## ERD
<img width="811" alt="스크린샷 2021-11-28 오후 11 28 36" src="https://user-images.githubusercontent.com/60090391/143772121-bcc68b34-a80a-4de9-8cdb-fdf052812147.png">

- 보통은 id값으로 넣는 게 일반적이라고 생각하지만, 주어진 요구사항에서 user의 id를 string값을 넣기를 원하고 있어서 딱히 foreign key로 연결하지 않고 독립된 테이블로 구성했습니다.
