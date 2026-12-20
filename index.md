---
---
*16 Aug 2024*  
![](Jan14stitch.jpg)  
## Signal Processing
  - [Aliasing and oversampling](../static/ImageProcessing/ao.html)
  - [Apple AirPod Pro as lame hearing aid](Apple/)  
  - [Chromatic aberration mitigation](https://blekenbleu.github.io/microscope/basics/CA.htm)  
  - [DeltaWave vs Wave Corrector](../static/ImageProcessing/DeltaWave_WaveCorrector.html)
  - [dimg - visual difference utility](../static/ImageProcessing/dimg.html)
  - [dither:&nbsp; noise is not always bad](../static/ImageProcessing/dither.html)
  - [Hugin image alignment](microscope/objectives/Hugin.htm)  
  - [LED color rendering meta-analaysis](../static/ColorRendering/)  
  - [Linear Equations, Matrices and PseudoInverse](../static/ImageProcessing/matrix.htm)
  - [Monotone Cubic Fits over an interval](../static/ImageProcessing/MonotoneCubic.htm)
  - [Neighborhood Mask Dithered Interpolation](../static/ImageProcessing/NMDI.html)
  - [Niquist was not wrong but is misunderstood](../static/ImageProcessing/Nyquist.html)
  - [Spatially-Varying Autofocus](../static/ImageProcessing/spatial.htm)
  - [Special Error Diffusion](../static/ImageProcessing/sped.html)
  - [TinyML:&nbsp; TensorFlow Lite on Arduino and microcontrollers](../static/ImageProcessing/TinyML.htm)  

### [Arduino custom ESP32 / STM32 USB sketches](Arduino/)
- e.g. for [harness tensioning](pedals/index.htm#hartens) servos
    - ESP8266 **WeMos D1 UNO R1** [(*background*)](Arduino/ESPDuino) is a COM device  
    - COM ports work from SimHub, but most sim games expect <a href="Windows/HID/#DI">DirectInput</a>
      - SimHub *directly* supports *real* Arduinos,  
        but can drive *any* COM port by **SimHub Custom Serial devices**  
        Some ESP32 / STM32 may appear as Arduino USB COM ports
- [Direct Drive harness tension](https://github.com/blekenbleu/Direct-Drive-harness-tension-tester)  
- [ESP32-S2, ESP32-S3](../static/ESP32/index.htm)  
- [**STM32 MIDI**](../static/USB/STM32MIDI.htm)
- [**mi-360** Xbox360 controller emulation](Arduino/mi360)
- [pedal sketches](Arduino/) for [STM32](pedals/STM32/) 
- SimHub USB-attached [PWM PC fans](Arduino/SimHubPWMfans/)
- [VJoySerialFeeder](Arduino/VJoySerialFeeder) -  [install](Arduino/vJoySFinstall)

### Arduino IDE [Alternatives](https://www.javacodegeeks.com/2018/08/10-arduino-ide-alternative.html)
Arduino 2 IDE (which adds debugging) [**was broken for me**](../static/Arduino2/install.htm#oopsie)

- [**VSCode**](../static/VSCodeArduino/index.htm), AKA Visual Studio **Code**, *a confusingly named editor/IDE wannabe*  
	- I use [**GVim**](https://www.vim.org/download.php) for source code edits  
	- [**VSCode-Arduino** extensions](../static/VSCodeArduino/index.htm) employ
		- [Arduino Command Line Interface (*Arduino-cli*)](https://arduino.github.io/arduino-cli/),  
	  which has [configuration file options per folder or root folder](https://arduino.github.io/arduino-cli/0.31/commands/arduino-cli_config_init/)
  - [**STM32 Black Pill** for *more capable* custom USB Arduino devices](Arduino/black.htm)
  - [**ESP32-S[2-3]**](../static/ESP32/) for **composite USB** and wireless Arduino devices  

### [Arduino USB](../static/ArduinoUSB/index.htm)  

## [Audio](../static/audio.htm)  
 &nbsp; [**Audio-Technica AT-LP140XP**](../static/AT-LP140XP/) microphonics  
 &nbsp; [**Altec Model 19**](../static/altec/)  
 &nbsp; [Blu-Ray movies on Windows PC](WinBluRay)  
 &nbsp; [**Carver AL-III**](../static/Carver/)  
 &nbsp; [Line 6 JTV-89F guitar](JTV89F/Variax)  
 &nbsp; [**Technics SL-7** direct drive linear tracking turntable](../static/SL-7/)  
 &nbsp; [**Thorens TD 160 MK II**](ThorensTD126MKII/README) with SME Series III  
 &nbsp; [Windows audio](Windows/WinAudio.htm)  
  
### [Cameras &amp; lenses (Canon)](../static/Canon/) &nbsp; [Sony A7 II](../static/A7II/index.html)  

### [Chromebook](ChromeBook/)

### [Ender-3 V3 SE](../static/Ender3V3SE/)

### [GitHub](../static/GitHubW11/index.htm)

### [HVAC](../static/hvac/index.htm)
- [Air filtration. REME](../static/hvac/index.htm)  
- [Air mover 34VAC control wiring, troubleshooting](../static/hvac/Fuse24VAC.htm)  

## [Microscopes and photomicography](microscope/)  
 &nbsp; **American Optical** [Series 10](microscope/#AO) / [Series 120](microscope/AO/) / [Reichert EPIStar](microscope/#EPIStar)  
 &nbsp; **Nikon** [Metaphot](microscope/Nikon/Metaphot/index.html) /
	Optiphot [100](microscope/Nikon/Optiphot_100/index.html) / [66](microscope/Nikon/index.html#66) [DIC](microscope/Nikon/Optiphot66_DIC/index.htm) /
   [2](microscope/Nikon/Optiphot_2/index.html) / [1](microscope/Nikon/Optiphot/index.html)  

## [MIDI](MIDI/), *including Android app* - [**SimHub plugin**](MIDI/plugin/)
 &nbsp; [Node.js **WebSocket MIDI server**](MIDI/midisrv)

### [OnShape CAD](../static/CAD/)
### [RainMachine irrigation](../static/RainMachine/) and weather  

## [Sim driving](pedals/)
- Logitech [G29 pedal mods](pedals/#pedals)
  - [STM32](pedals/STM32/) - programmable USB dongle can be configured as [HID gamepad](Windows/HID/)
  - [ESP8266](pedals/ESP8266) - CH340 USB chip can appear *only* as a COM port to Windows
  - [**analog pedals**](pedals/#pedals) plugged into [SimXperience AccuForce or Ricmotech MiniMite controller](pedals/#analog)  
- [ShakeSeat](pedals/PuckSeat.htm#shakeseat)  
- SimHub USB-attached [PWM PC fans](Arduino/SimHubPWMfans/)
- [TH8A](pedals/#TH8A) Thrustmaster shifter mods
- [wheels for GT racing in VR](pedals/steering.htm)  

## [SimHub](SimHub/) sim driving telemetry processing
- [Bass Shaker Profiles](pedals/shakeit.htm) for [pedals](pedals/index.htm#haptic) and [ShakeSeat](pedals/index.htm#shakeseat)
- [Custom serial profiles](Arduino/shsds.htm) e.g. for [harness tensioning](pedals/index.htm#hartens)  
	- [corresponding Arduino sketches](Arduino/) for [STM32](pedals/STM32/) 
- [Plugins](../static/SimHub/index.htm) 
	- [Fake8](https://github.com/blekenbleu/Fake8) properties and 8-bit serial data for [Custom serial profiles](Arduino/shsds.htm)  
	- [JSONio](https://github.com/blekenbleu/JSONio) for per-car properties e.g. in [ShakeIt Bass Shaker Profiles](pedals/shakeit.htm)  
	- [MIDIio](MIDI/plugin/) including [vJoy](https://github.com/blekenbleu/vJoySDK) and [Direct Input controllers](Windows/HID/index.htm#DI)  
	- [OxyPlot](https://github.com/blekenbleu/OxyPlotPlugin) XY scatter plot plot one SimHub property vs another  
	- [XtraMouse](https://github.com/blekenbleu/XtraMouse) use a second mouse to directly control SimHub properties, e.g. for MIDIio  

### [Somnium VR1](VR1) - premium PC XR headset
### Authentication
- [iOS and 2FAS](../static/auth/2fas.htm)
- [BitWarden and passkeys](../static/auth/passkeys.htm)

### [USB](../static/USB/index.htm)

## [Virtual Reality (VR) and Mixed Reality (MR)](XR/)  
- [Glossary](XR/Glossary)  
- [OpenVR vs OpenXR](XR/mbucchia.html)
- [Samsung Odyssey+ and HP Reverb for Assetto Corsa](pedals/#hmd)  
  using [SteamVR](https://steamcommunity.com/app/250820)
  and [Windows Mixed Reality (WMR)](https://learn.microsoft.com/en-us/windows/mixed-reality/enthusiast-guide/)  
- Virtual desktops, Immersed and
  [vergence-accommodation conflict](https://medium.com/vrinflux-dot-com/vergence-accommodation-conflict-is-a-bitch-here-s-how-to-design-around-it-87dab1a7d9ba).  
  [Immersed](https://www.immersed.com/) has one of the better known
  [remote collaboration software apps](https://www.roadtovr.com/vr-apps-work-from-home-remote-office-design-review-training-education-cad-telepresence-wfh/),  
  and has opted, along with e.g. [Somnium](https://store.steampowered.com/app/875480/Somnium_Space_VR/),
  to develop [their own XR headset](https://www.roadtovr.com/immersed-visor-pre-orders-500/).  
  While Immersed software seems more practical,  
  their headset seems less credible than the
  [**Somnium VR1**](XR/VR1.html).  

### **vJoy** [C# SDK](https://github.com/blekenbleu/vJoySDK)  
  - [added to SimHub **MIDIio plugin**](MIDI/plugin/)
  - [Windows Joystick HID](Windows/HID/) shared with SimHub
  - [Windows 10 vJoy installation](Windows/HID/vJoy/)
     - [Arduino VJoySerialFeeder](Arduino/VJoySerialFeeder) -  [install](Arduino/vJoySFinstall)
     - [Arduino **mi-360** Xbox360 controller emulation](Arduino/mi360)

## [Windows](Windows/)
- [Alienware Aurora R7 crashing and overheating](Windows/R7.htm) - [Windows 11](Windows/Eleven.htm)
- [**Antec Phantom VR build** &nbsp; i5-13600, Galax RTX 4090](Windows/PhantomVR.htm)  
- [Gateway DX4870-UB318 i5-3330](Windows/Gateway.htm)
- [HID game controllers and SimHub](Windows/HID/)  &nbsp; [Serial-Lab](Windows/SerialLab)
- [MSYS2](Windows/MSYS2/)
- [PC misguided buying - January 2022](Windows/PC)  
  - [Flight Simulator 2020 and Alienware Area 51 R2](Windows/FS2020)
  - [H670 ATX motherboards](Windows/H670ATX) *cannot underVolt*
- [RAMdisk](../static/RAMdisk/index.htm)  
- **Routers, modems and SAN**:  
  - [Buffalo LinkStation 210](../static/network/LinkStation.htm)  
  - [Sagemcom F@st 5260, FreshTomato and Linksys EA6500v2](../static/network/FreshTomato.htm)  
  - [Spectrum modem and router regressions](../static/network/Spectrum.htm)  
  - [**Synology DiskStation DS920 NAS+**](../static/network/DS920.htm)  
  - [**Synology Active Backup**](../static/network/ActiveBackup.htm)  
- [Serial ports](../static/SerialPorts/index.htm)  
- **[Sound and VoiceMeeter](Windows/WinAudio.htm), [VST hosts](Windows/VSThost.htm) and [VST3 plugins](Windows/steinberg/)**  
- Storage shortage:&nbsp;  [Dell Inspiron 13 7000 2-in-1 Windows 10 NVMe SSD](Windows/NVMe/Inspiron13.htm)  
- [Vim and X-Mouse](VimTXmouse)
- Visual Studio Community *abuse*:&nbsp; [shared installation](VSC2017)
- [Windows 10 boot from NVMe on PCIe PCs without NVMe BIOS](Windows/NVMe/)  

---

#### [Anker PowerCore Fusion 10000 20W USB-C Portable Charger](../microscope/Anker.htm)
#### [COVID-19 plots](../static/covid)

---

### [GitHub Pages:&nbsp; Jekyll Installation How-(not)-To](pages)

[**Site Map**](SiteMap.htm)  

**[W3C Link Checker](https://validator.w3.org/checklink)**  

[GitHub repository](https://github.com/blekenbleu/blekenbleu.github.io)
for this markdown  

[![Auction Sniper](https://www.gixen.com/images/gixenlink.gif)](https://www.gixen.com/index.php)
