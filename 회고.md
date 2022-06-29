## 20220628
- 진행한 일: 
  - PlayView 레이아웃 구현
  - FirebaseManager upload, fetch, remove 기능 펑션 구현
- 앞으로 진행해야할 일
  - FirebaseManager text
  - 네트워크 통신중 에러가 발생했을때 리턴할 에러 열거형 구현

## 20220629
- 진행한 일:
  - audioengine 관련 공부
  - AVAudioEngine은 오디오 노드들의 그래프 관리, 오디오 재생 제어, 실시간 렌더링 제약사항을 수정할 수 있도록 도와주는 객체이며 AVFoundation에 속해있다
    - audioPlayer
      - 일반 AVAudioPlayer를 사용하면 피치조절이 안된다
      - AVAudioUnitTimePitch 객체를 통해서 오디오 파일의 스피드와 피치를 조절 가능하다
    - audioRecoder
      - sampleRate를 조절하여 입력 주파수를 조절할 수 있다 (입력주파수 * 2 = sampleRate)
      - installTap의 클로저블럭의 buffer를 가지고 입력의 파형 데이터를 얻을 수 있다
- 모르는점
  - 입력파형데이터를 얻는 로직이 잘 이해가 안된다
- 앞으로 진행해야 할 일
  - 프로젝트에서 AudioManager 객체를 만들어서 레코딩, 플레이를 담당하게 해야한다
  - 입력파형데이터를 가지고 파형뷰를 만들어야 한다
  - 레코딩한 파일을 저장 및 불러오기를 하기 위해 FileManager 를 공부해야 한다