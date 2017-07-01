# [Playing Audio Programatically](https://www.raywenderlich.com/69369/audio-tutorial-ios-playing-audio-programatically-2014-edition)

## 播放音频的方法：

- Systerm Sound Services
- AVAudioPlayer
- Audio Queue Service
- OpenAL 

## System Sound Services

通常用于播放警告声音，或者简单的游戏声音。

```
NSString *pewPewPath = [[NSBundle mainBundle] 
    pathForResource:@"pew-pew-lei" ofType:@"caf"];
NSURL *pewPewURL = [NSURL fileURLWithPath:pewPewPath];
AudioServicesCreateSystemSoundID((__bridge CFURLRef)pewPewURL, &self.pewPewSound);
AudioServicesPlaySystemSound(self.pewPewSound);
```

> 将 pewPewSound 定义成实例变量或者属性很重要。

### 缺点
- 只支持的数据格式： pcm ima4
- 只支持文件格式：caf，aif，wav
- 少于30s
- 必须马上播放（？？）
- 只能同时播放一个
- 更多见（Multimedia Programming Guide）

## AVAudioPlayer

@import AVFoundation

```
NSError *error;
self.backgroundMusicPlayer = [[AVAudioPlayer alloc]
initWithContentsOfURL:backgroundMusicURL error:&error];
[self.backgroundMusicPlayer prepareToPlay];
[self.backgroundMusicPlayer play]; 
```
### 优点
- 同时播放多个（对应多个AVAudioPlayer）
- 你的app 在后台也能播放

### 缺点
- 慢

### 注意事项

- 如果你在播放背景音乐，你应该检查是否有其他的音乐在播放。因为你不想同时播放两个
- 如果来了一个电话，用户点击拒绝接听，默认情况下，AVAudioPlayer 是会停止的，你能通过实现AVAudioPlayerDelegate中的 audioPlayerEndInterruption:withOptions  方法，来重新启动

[sample code](https://koenig-media.raywenderlich.com/uploads/2014/04/ATBasicSounds2014A.zip)还展示了如何使用AVAudioSessions


## OpenAL
快平台的语音库，很难学。

别人在其上的封装：[SoundEngine](https://github.com/alexrestrepo/SoundEngine)

Cocos2D 里面也有很好用的声音引擎。

## 更多的资料

- [Core Audio Overview](https://developer.apple.com/library/content/documentation/MusicAudio/Conceptual/CoreAudioOverview/Introduction/Introduction.html)

- [Audio Session Programming Guide](https://developer.apple.com/library/content/documentation/Audio/Conceptual/AudioSessionProgrammingGuide/Introduction/Introduction.html)


