[来自](https://www.raywenderlich.com/69367/audio-tutorial-ios-converting-recording-2014-edition)

### 命令行工具

- 播放：afplay

- 详情：afinfo

- 转换：afconvert

> afconvert -d [out data format] -f [out file format] [in file] [out file]


### 专业录制工具

[GarageBand](https://itunes.apple.com/us/app/garageband/id682658836?mt=12&ls=1)

[Audacity](https://sourceforge.net/projects/audacity/)

> 很可能输出的格式是BEI16，如果要在iOS app 上用，需要转换成LEI16
> afconvert -d LEI16 -f 'caff' input.file output.caf
