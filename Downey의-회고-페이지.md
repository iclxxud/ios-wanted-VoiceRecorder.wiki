# 개발 계획
- MVC에 Coordinator 패턴을 적용 -> Massive VC를 덜어내기 위해서
- MVC에서 MVVM으로 변경 -> VC에 UI의 코드만 남기고, logic을 분리해내기 위해서.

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