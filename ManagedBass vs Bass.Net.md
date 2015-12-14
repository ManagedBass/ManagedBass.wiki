Criteria | Bass.Net | ManagedBass
---------|----------|-------------
Licensing | Needs to be licensed for commercial use and a Registration Key to be applied to suppress popups | Free
Source Code | Closed | Open Source
Member Naming | C-style, e.g.`BassWma.BASS_WMA_EncodeOpenFile()` | C#-style, e.g. `BassWma.EncodeOpenFile()`
Testing | Well tested | Not that well tested
Documentation | Well documented | Not well documented. Need Help.
Cross Platform | Multiple libraries to target different platforms | Intended to be a single library to target Windows, Xamarin.Android, Linux and OSX
NuGet | No | Yes
Plugin Support | Different dedicated classes for each Plugin | A Single class to wrap most plugins. (More effective on Windows)
Configurations | Bass.Get/SetConfig methods | Static Properties on respective classes

## More Differences
* `Effects` are implemented as classes that provide full effect functionality through their Methods and Properties.
* Managed types are provided for Channel, its derivatives and Devices.
