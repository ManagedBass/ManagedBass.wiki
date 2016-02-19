# IAudioFileWriter
Writes audio to a file.
Take care to use the correct Resolution.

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

// Recording and ACMEncodedFileWriter use Resolution.Short by Default
var R = new Recording();

// Call Writer.Write() methods to encode audio.
R.DataAvailable += (b) => Writer.Write(b.Pointer, b.ByteLength);

// Wait for a while...

R.Dispose();

Writer.Dispose();
```
