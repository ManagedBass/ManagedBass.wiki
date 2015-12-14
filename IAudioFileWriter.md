# IAudioFileWriter
Writes audio to a file.

## WaveFileWriter
Writes a .wav audio file.

## WmaFileWriter
Writes a .wma audio file.  
Requires: basswma.dll

## ACMEncodedFileWriter
Encode audio files using ACM codecs.  

e.g. Recording Microphone audio to an Mp3 file (without using LAME!)
```csharp
IAudioFileWriter Writer = new ACMEncodedFileWriter(SaveFilePath, WaveFormatTag.Mp3);

// Call Writer.Write() methods to encode audio.

Writer.Dispose();
```
