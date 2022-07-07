# 개발 계획
- MVC에 Coordinator 패턴을 적용 -> Massive VC를 덜어내기 위해서
- MVC에서 MVVM으로 변경 -> VC에 UI의 코드만 남기고, logic을 분리해내기 위해서.

- 구현 계획 :
   1. Firebase 구현 study
   2. FileManger 기능 적용하고, firebase 기능 적용 -> localDownload 시, localFileSystem URL을 제공해야함.
   3. Coordinator 적용하고,
   4. AVFoundation 기능 적용
   5. waveView 구현, recordView: JMIN, listView: oyat, playView: Downey
   6. 1차 리드미 작성
   7. 선택) MVVM 적용.
   8. 7 성공 시 readme 재 작성.

- 할 일 :
  - 앱 Flow 설계
  - UML
 
# 2022 06 28

- 진행 한 일 : 
  - 프로젝트 진행 방향을 좀 더 상세하게 정의
  - RecordView UI 구성

- 삽질 :
  1. stackView.translatesAutoresizingMaskIntoConstraints를 false로 설정하지 않아서 layout 오류가 났다........

- 내일 계획 : 
  1. 모든 이슈를 작성.
  2. 미비한 이슈 및 assignee의 수정
  3. 개발할 로직 target 선정 및 study 및 개발

# 2022 06 29

- 진행 한 일 :
  - AVAudioEngine study 진행 중
    - 저장된 파일을 재생하며 파형을 그리기 위한 값을 얻는데는 성공.
    - 하지만 저장된 AVAudioFile의 내부 값을 통해서 한 번에 파형의 data를 얻는데 난항을 겪는 중.
    - 하지만, 결국에 내부값을 다 얻어올 수 있었고, forward, backward 이동까지 마쳤다.
  - 남은 기능 : 
    - playView의 재생중인 녹음이 현재 어디에 재생중인지 나타내는 기능이 남았음.
    

- 진행 할 일 : 
  - 구현한 내용 중 이해를 못한 부분에 대한 이해.
  - 얻어진 data를 waveView로 그려야 함.
  - 구현한 내용을 가독성, 재사용성을 고려하여 class화 시키기. ( 추후 진행 예정 )

# 2022 06 30

- 진행 한 일 :
  - Firebase study 진행 중
  - AVAudioEngine 기능 리팩토링 및 잔여 Study
  - 오디오 파일을 통해 wave를 그릴 data추출 기능 구현
  - seek 기능 구현 (음악 파일 시간 이동)
  - AVAudioRecoder를 이용하여 녹음 기능 구현
  - AVAudioEngine을 통한 Play 기능, Pitch 조절 기능 구현

- 진행 할 일 
  - AVAudioEngine의 기능을 wrapping 할 객체 구현
  - wrapping한 객체의 설계

# 2022 07 01

- 진행 한 일 :
  - AVAudioEngine 기능 취합.
  - But, 취합에 애로사항 존재. 이를 어떻게든 해결해야 한다.

- 진행 할 일 
  - AVAudioEngine의 기능을 wrapping 할 객체 구현
  - wrapping한 객체의 설계
  - 로직을 담고 있는 객체들의 작동 인터페이스와 모아서 사용하는 중간 객체 설계

# 2022 07 02

- 진행 한 일
  - AudioManager class refactoring
    - 가독성을 고려
    - property가 많으므로, 줄이려고 시도를 했다. -> 순수함수로 만들고자 함
    - method와 variable의 명명을 고민했다.

- 생각 해 볼 것
  - 로직 객체를 사용하는 중간 객체가 필요할까?

# 2022 07 04

- 진행 한 일
  - PlayView의 VolumeSlider, play, stop, skip 5sec forward, backward, pitch 변경 기능 적용.
  - 로직 객체의 생성을 SceneDelegate에서 하며, AppCoordinator에 이를 전달하고, 각 VC에 전달하는 DI 방식 적용.
     - 이를 통해 객체를 SceneDelegate에서 관리 중이므로, 쉬운 유지보수를 꾀할 수 있음.
  - AudioManager의 현재 frame을 계산하는 method refactoring
  - AudioManager skip 기능 실행 시, schedule된 파일의 handler의 작동 유무를 판단하는 flag 적용
    - 이런 방식을 좋아하진 않지만, 좋은 방법이 생각나지 않음.
  - Observer Pattern 적용

- 진행 중인 일
  - grayTransparentView의 dynamic layout 적용 중. -> 현재 재생중인 frame을 표기하는 기능임. method injection을 통해 구현함.

- 팀 리딩 관련
  - 업무 분장 실패에 따른 일정 Delay가 발생.ㅎㅎ,,,

# 2022 07 05 

- 진행 한 일
  - 오디오파일의 재생 위치에 따른 waveView의 layout 구현
  - skip 등 기능에도 잘 작동하는지 테스트 완료
  - 재생중인 파일의 재생 위치 ratio를 계산.
  - ratio 계산 결과값에 따른 오디오파일의 종료 구현

- 진행 할 일
  - ReadMe 작성
  - 컨벤션 결정하고, 리팩토링
  - 가독성 측면에서 리팩토링.

# 2022 07 07

- 진행 한 일
  - AudioManager의 객체 책임 분리
  - AudioManager에 Player와 Recorder의 공통 method를 구현해 놓고,
  - AudioPlayable protocol을 구현 DefaultAudioPlayer에 채택하여, 유연성을 확보하며 구현
  - DefaultAudioRecoder 또한 AudioRecordable 프로토콜을 채택하여 구현.

- 소감 : 객체를 책임에 따라 분리하는 것은 처음은 아니나, DI를 구현하여 놓고, 객체를 분리한 적은 처음이다. DI를 구현하는 것은 유지보수의 용이성과 의존성 역전을 위함 이라고 인지하고 있는데, 이번에 객체를 분리하며 느낀것은, 각 View마다 instance가 존재하지 않기 때문에, instance의 init하는 위치에서 적절히 수정하면, 누락된 View 없이 수정할 수 있다는 것을 느꼈다. 이번 refactoring에서는 protocol 채택과 매개변수의 변형이 동시에 진행되었다. 이로인해 객체 전달 과정또한 수정이 가해졌지만, 기존에 protocol을 통해 객체를 전달했다면, 이와같은 과정은 축약되었을 것으로 예상한다. 또는, DI Container 방식을 채용하여, 로직 객체의 전달을 
```swift

struct Depedencies { // 이와 같이 구현해놓고 전달하도록 구현하였었더라면
  let audioManager: AudioManager
  let pathFinder : PathFinder
  let firebaseManager: FirebaseStoragemanager
}

struct Dependencies { // 이와 같이 수정하여 매개변수 수정이 더 쉬웠을 수도 있다.
  let audioplyer: AudioPlayable
  let audioRecoder: AudioRecordable
  let pathFinder : PathFinder
  let firebaseManager: FirebaseStoragemanager
}
```
clean MVVM architecture를 공부하며, 배운 지식이 파편적으로나마 도움이 됨을 느꼈다.