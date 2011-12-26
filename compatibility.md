# iOS device compatibility

* iPhone 5.0 Simulator: All sample apps work at 22050Hz and 44100Hz; solo ambient audio session category is not available (as reported by the PdSettings sample app)
* iPod Touch 2g iOS 4.2.1: 
 * PdTest01 44100Hz: Input and output work. Some noise from input on startup but seems clear after that. 22050Hz: Input and output both work. Periodic noise coming from input.
 * PdTest02 and PolyPatch work correctly.
 * PdSettings: all settings work correctly with the exception of 2ch input only playing through left output.
 * WaveTables: working correctly. Audio pauses momentarily on screen rotation.
* iPad 1 iOS 5.1
 * All sample apps work at 22050Hz and 44100Hz
* iPhone (iOS 4.3 & 5.0.1)
 * setting inputEnabled to YES on audioController setup causes audio to output from the (much quieter) earpiece speaker.
* Document your experiences here!

