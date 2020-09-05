The first argument to the mex-function is a string which specifies the function to execute. The following functions are available:

* GetVersion
* Open
* GetSubBlockBitmap
* GetInfo
* GetScaling
* GetMetadataXml
* GetSingleChannelScalingTileComposite
* Close
* GetDefaultDisplaySettings


## GetVersion

The function returns a struct containing version information. It does not take any arguments.

![CZIGetInfo sample](https://github.com/ptahmose/MEXlibCZI/blob/master/doc/pictures/getversion_sample.PNG)

## Open

The specified file (second argument) is opened, and a handle for the document is returned.

![CZIGetInfo sample](https://github.com/ptahmose/MEXlibCZI/blob/master/doc/pictures/open_sample.PNG)
