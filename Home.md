Welcome to the Motivation-Radio-BLEMIDI wiki!

Bluetooth Tips:

iOS is terrible at finding Bluetooth Low Energy devices. Once it finally finds the device and connects it remembers and should connect easily from then on (unless you "forget" the device). The best app I have found for this is Adafruit's Bluefruit app - it finds BTLE devices very quickly and reliably. Connect to Motivation Radio once with Bluefruit and you should be good to go. Some apps work with Core MIDI but they don't know how to connect to a Bluetooth MIDI device. They will work if you connect first in an app that does know about Bluetooth MIDI devices. Midimittr works well and its free.

Apple Core MIDI allows multiple iOS apps to use the same BTLE MIDI device - just keep track of which app is using which MIDI channels or you may not get what you expect.

The default Motivation Radio BTLE device name is "MRAD1" but you can easily change it in the sketch. Another gotcha - iOS  doesn't seem to like long BTLE device names so keep the name short. If you have more than one Motivation Radio I suggest calling the additional modules "MRAD2" etc. Motivation Radio modules can be cascaded using the front panel MIDI jacks!

Great iOS Apps for Eurorack (IMO):

Adafruit's Bluefruit - mentioned above, very handy for finding and getting BTLE info from devices - Free

MIDI Wrench - great for seeing what MIDI messages are being sent/received - Free

Midimittr - mentioned above. Handy for connecting/disconnecting MIDI devices

Ribn - really great 8 channel ribbon controller app with automation. BLEMIDI works very well as a CC controller with this app. $2.99

AUXY - great little piano roll sequencer/drum machine/song composer. the older free version supports MIDI out. Connect to Motivation Radio with another app first and it will show up in the MIDI output device list

TouchOSC - Create a custom UI with sliders, switches, pots, X/Y pads etc and send those controls to your rack wirelessly via Motivation Radio. Supports MIDI and/or OSC messages. Really awesome! Approx $5.

Refraktions - touch controller with automation and AI. Designed specifically for controlling live synth performances. Approx $5.

Xequence - great multi track MIDI recorder and sequencer. Approx $10.

Quantum - great 960 style MIDI sequencer - super flexible. Approx $10

Different Drummer - Generative music app. Takes a while to learn. Much more than a drum machine, it can create very interesting music based on cyclic waves. I love it! Approx $5.



