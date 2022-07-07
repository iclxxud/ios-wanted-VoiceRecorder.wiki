
![uml_audioRecoder](https://user-images.githubusercontent.com/68788135/177757356-53dd6617-a90c-46a4-b254-7b4e5a0cc43c.png)


```
@startuml
' STYLE START
hide empty members
skinparam shadowing false
' STYLE END

class "AppCoordinator" as AppCoordinator << (C, DarkSeaGreen) >> { 
  ~navigationController : UINavigationController
  -audioPlayer : AudioPlayable!
  -audioRecoder : AudioRecodable!
  -pathFinder : PathFinder!
  -firebaseManager : FirebaseStorageManager!
  ~init(navigationController:audioPlayer:audioRecoder:pathFinder:firebasemanager:)
  ~start()
  ~presentRecordView()
  ~presentPlayView(selectedFile:) 
}
class "Coordinator" as Coordinator << (P, GoldenRod) protocol >> { 
  ~navigationController : UINavigationController
  ~start() 
}
class "PlaybackTimeTrackerable" as PlaybackTimeTrackerable << (P, GoldenRod) protocol >> { 
  ~trackPlaybackTime(with:) 
}
class "AudioPlayable" as AudioPlayable << (P, GoldenRod) protocol >> { 
  ~pitchMode : AudioPitchMode
  ~delegate : PlaybackTimeTrackerable?
  ~startPlay(fileURL:)
  ~stopPlay()
  ~pausePlay()
  ~skip(for:filePath:)
  ~controlVolume(newValue:)
  ~calculateBufferGraphData(width:filePath:) 
}

class "DefaultAudioPlayer" as DefaultAudioPlayer << (C, DarkSeaGreen) >> { 
  -seekFrame : AVAudioFramePosition
  -audioPlayerNode
  -changePitchNode
  -isSkip
  ~pitchMode : AudioPitchMode
  ~delegate : PlaybackTimeTrackerable?
  -preparePlayEngine(_:)
  -preparePlay(filePath:)
  ~startPlay(fileURL:)
  ~stopPlay()
  ~pausePlay()
  ~skip(for:filePath:)
  ~controlVolume(newValue:)
  -validateStopPlayBack(isSkip:)
  -validateFrameEdge(with:limit:)
  ~calculateBufferGraphData(width:filePath:)
  -getCurrentFramePosition(nodeTime:audioFile:moveOffset:) 
}
class "AudioManager" as AudioManager << (C, DarkSeaGreen) >> { 
  ~audioEngine
  ~init()
  ~getAudioFile(filePath:)
  ~removeEngineNodes() 
}
class "AudioManager" as AudioManager12 << (X, Orchid) extension >> { 
  getPlayTime(filePath:)
  getPlayTime(filePath:)
  getPlayTime(audioFile:)
  getChannelData(audioFile:)
  scalePower(power:) 
}
class "PathFinder" as PathFinder << (C, DarkSeaGreen) >> { 
  -manager
  -baseAppDirPath
  ~lastUsedUrl : URL!
  ~lastUsedFileName : String!
  ~basePath : URL
  ~init()
  ~getPath(fileName:)
  ~getTimeNow()
  ~getPathWithTime()
  ~checkLocalIsExist(fileName:)
  ~deleteLocalFile(fileName:) 
}
class "AudioBufferLiveDataDelegate" as AudioBufferLiveDataDelegate << (P, GoldenRod) protocol >> { 
  ~communicationBufferData(bufferData:) 
}
class "AudioRecodable" as AudioRecodable << (P, GoldenRod) protocol >> { 
  ~delegate : AudioBufferLiveDataDelegate?
  ~cutOffFrequency : Float
  ~startRecord(filePath:)
  ~stopRecord() 
}
class "DefaultAudioRecoder" as DefaultAudioRecoder << (C, DarkSeaGreen) >> { 
  -audioEQ
  -audioEQFilterParameters
  -inputNode
  -mixerNode
  ~delegate : AudioBufferLiveDataDelegate?
  ~cutOffFrequency : Float
  -createAudioFile(filePath:)
  -prepareRecordEngine(format:)
  -prepareAudioEQNode()
  -record(filePath:)
  ~startRecord(filePath:)
  ~stopRecord()
  -calculateBufferGraphData(buffer:) 
}
class "FirebaseStorageManager" as FirebaseStorageManager << (C, DarkSeaGreen) >> { 
  -storage
  -storageReferenceStr
  ~init()
  ~uploadVoiceMemoToFirebase(with:fileName:playTime:completion:)
  ~fetchVoiceMemoAtFirebase(with:localPath:completion:)
  ~removeVoiceMemoInFirebase(with:completion:)
  ~listAll(completion:)
  ~getMetaData(fileName:completion:) 
}
class "SceneDelegate" as SceneDelegate << (C, DarkSeaGreen) >> { 
  ~window : UIWindow?
  ~appCoordinator : Coordinator!
  ~audioPlayer
  ~audioRecoder
  ~firebaseStorageManager
  ~pathFinder : PathFinder!
  ~scene(_:willConnectTo:options:)
  -configureAudioSession()
  -requestPermission() 
}

class "WaveFormView" as WaveFormView << (C, DarkSeaGreen) >> { 
  ~waveFormViewMode : WaveFormViewMode
  ~waveforms
  -caLayer : CAShapeLayer!
  -barWidth : CGFloat
  -count
  ~init(frame:)
  ~init(coder:)
  -shiftWaveform()
  ~restartWaveForm()
  ~draw(_:)
  -drawPlayViewWaveForm()
  -drawRecordViewWaveForm()
  -createBezierPath()
  -validateWaveFormData(wave:)
  -createWaveFormBar(with:path:mode:) 
}
class "VoiceMemoListViewController" as VoiceMemoListViewController << (C, DarkSeaGreen) >> { 
  -pathFinder : PathFinder!
  -firebaseManager : FirebaseStorageManager!
  ~coordinator : AppCoordinator?
  -voiceMemoListAllData : [String]
  -tableView : UITableView
  -rightButton : UIBarButtonItem
  ~init(pathFinder:firebaseManager:)
  ~init(coder:)
  ~viewDidLoad() 
}
class "UITableViewDataSource" as UITableViewDataSource << (X, Orchid) extension >> { 
  tableView(_:numberOfRowsInSection:)
  tableView(_:cellForRowAt:)
  tableView(_:commit:forRowAt:) 
}

class "UITableViewDelegate" as UITableViewDelegate << (X, Orchid) extension >> { 
  tableView(_:didSelectRowAt:)
}
class "VoiceMemoListViewController" as VoiceMemoListViewController15 << (X, Orchid) extension >> { 
  -fetchFirebaseListAll()
  -convertSecondToMinute(time:)
  -addButtonTouched()
  recordViewUploadComplete(_:) 
}

class "VoiceMemoPlayViewController" as VoiceMemoPlayViewController << (C, DarkSeaGreen) >> { 
  -audioFileName : String?
  -audioPlayer : AudioPlayable!
  -pathFinder : PathFinder!
  -firebaseManager : FirebaseStorageManager!
  -grayTransparentViewWidthConstant : NSLayoutConstraint!
  -titleLabel : UILabel
  -waveFormView : WaveFormView
  -pitchSegmentedController : UISegmentedControl
  -volumeLabel : UILabel
  -volumeSlider : UISlider
  -playOrPauseButton : UIButton
  -skipBackward5SecondButton : UIButton
  -skipForward5SecondButton : UIButton
  -playButtonStackView : UIStackView
  -grayTransparentView : UIView
  ~init(nibName:bundle:)
  ~init(coder:)
  ~init(audioFileName:audioPlayer:pathFinder:firebaseManager:)
  ~viewDidLoad()
  ~viewWillDisappear(_:)
  ~viewDidLayoutSubviews() 
}
class "VoiceMemoPlayViewController" as VoiceMemoPlayViewController17 << (X, Orchid) extension >> { 
  -playOrPauseButtonTouched(_:)
  -skip5SecondsButtonTouched(_:)
  -pitchChangeSegmentedControllerTouched(_:)
  -sliderValueDidChange(_:)
  -audioPlaybackTimeIsOver(_:) 
}

class "VoiceMemoRecordViewController" as VoiceMemoRecordViewController << (C, DarkSeaGreen) >> { 
  -pathFinder : PathFinder!
  -audioRecorder : AudioRecodable!
  -audioPlayer : AudioPlayable!
  -firebaseManager : FirebaseStorageManager!
  -waveFormView : WaveFormView
  -cutoffFrequencyLabel : UILabel
  -cutOffFrequencySlider : UISlider
  -playTimeLabel : UILabel
  -playOrPauseButton : UIButton
  -recordButton : UIButton
  -skipForward5SecondsButton : UIButton
  -skipBackward5SecondsButton : UIButton
  -playButtonStackView : UIStackView
  ~init(pathFinder:audioPlayer:audioRecorder:firebaseManager:)
  ~init(coder:)
  ~viewDidLoad()
  ~viewWillDisappear(_:)
}
class "VoiceMemoRecordViewController" as VoiceMemoRecordViewController20 << (X, Orchid) extension >> { 
  -hiddenPlayRelatedButtons(_:)
  -convertSecondToMinute()
  -uploadVoiceMemoToFirebaseStorage()
  -validateUploadFinish() 
}
class "VoiceMemoRecordViewController" as VoiceMemoRecordViewController21 << (X, Orchid) extension >> { 
  -recordButtonTapped(_:)
  -playOrPauseButtonTouched(_:)
  -skip5SecondsButtonTouched(_:)
  -cutOffFrequencySliderValueChanged(_:)
  -audioPlaybackTimeIsOver(_:) 
}
class "VoiceMemoRecordViewController" as VoiceMemoRecordViewController22 << (X, Orchid) extension >> { 
  presentationControllerDidAttemptToDismiss(_:) 
}

class  "Dependencies" as Dependencies <<(Dependency inversion)>> {
}

PathFinder <|.. Dependencies : depedency
FirebaseStorageManager <|.. Dependencies : depedency
DefaultAudioRecoder <|.. Dependencies : depedency
DefaultAudioPlayer <|.. Dependencies : depedency

Dependencies <|.. AppCoordinator : dependency

VoiceMemoListViewController <-left- AppCoordinator: present
VoiceMemoRecordViewController <-right- AppCoordinator: present
VoiceMemoPlayViewController <-up- AppCoordinator: present

SceneDelegate <--- DefaultAudioRecoder : association
SceneDelegate <--- DefaultAudioPlayer : association
SceneDelegate <--- PathFinder : association
SceneDelegate <--- FirebaseStorageManager : association
SceneDelegate <--- AppCoordinator : association

VoiceMemoRecordViewController <-down- WaveFormView : association
VoiceMemoPlayViewController <-down- WaveFormView : association


Coordinator <|-- AppCoordinator : inherits
AudioManager <|.. AudioPlayable : inherits
AudioPlayable <|.. DefaultAudioPlayer : confirms to
AudioManager <|.. AudioRecodable : inherits
AudioRecodable <|.. DefaultAudioRecoder : confirms to
UITableViewDelegate <-up- VoiceMemoListViewController : inherits
UITableViewDataSource <-up- VoiceMemoListViewController : inherits

PlaybackTimeTrackerable <-right VoiceMemoPlayViewController : confirms to
AudioBufferLiveDataDelegate<-up VoideMemoRecordViewController : confirms to

AudioManager <.. AudioManager12 : ext
VoiceMemoListViewController <.. VoiceMemoListViewController15 : ext
VoiceMemoPlayViewController <.. VoiceMemoPlayViewController17 : ext
VoiceMemoRecordViewController <.. VoiceMemoRecordViewController20 : ext
VoiceMemoRecordViewController <.. VoiceMemoRecordViewController21 : ext
VoiceMemoRecordViewController <.. VoiceMemoRecordViewController22 : ext

@enduml
```