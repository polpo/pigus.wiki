# Raspberry Pi Pico status:

## Rough plan of experimentation/implementation:

✅ = done, 📝 = work in progress, 💭 = still to be done

✅ Design prototype PCB  
✅ Source parts & build prototype PCB  
✅ Create ISA bus interface code in PIO  
✅ Copy over GUS emulation code from `sw/` directory and adapt to PIO programming model  
✅ Implement port-only emulation of GUS  
✅ Optimize GUS emulation to achieve 14 channels at 44.1KHz audio output  
✅ Speed up PSRAM access to be fast enough for GUS sample playback  
📝 Implement IRQs  
💭 Implement sample upload via DMA  
💭 Investigate integrating RP2040 microcontroller directly to be able to use more GPIOs  
💭 Implement MIDI out on Pico UART  
💭 Design release candidate PCB  

## Known issues

* UART output is not possible when all peripherals (I2S DAC, PSRAM) are being used. USB stdio is too interrupt-intensive and [semihosting stdio is extremely slow from what I've been able to get working](https://forums.raspberrypi.com/viewtopic.php?t=338031). I have a potential hardware design to get back the BUSOE signal (which is conveniently on a GPIO with UART TX alternative function) by triggering the bus interface with a latch circuit.

# "Big" Raspberry Pi status:

## Rough plan of experimentation/implementation:

✅ = done, 📝 = work in progress, 💭 = still to be done

✅ Design prototype PCB, with level shifters and lines for IRQ and DMA  
✅ Source parts & build prototype PCB  
✅ Run RPiISA code on Linux on prototype PCB, validating level shifters, changing design/bodging as needed  
✅ Port RPiISA code to [Circle](https://github.com/rsta2/circle), using PWM audio out  
✅ Extract [GUS emulation code from DOSBox](https://github.com/dosbox-staging/dosbox-staging/blob/main/src/hardware/gus.cpp)  
✅ Implement port-only emulation  
✅ Implement IRQs  
📝 Implement sample upload via DMA  
💭 Investigate moving GPIOs to free up I2S pins for better audio output quality via external DAC  
💭 Design release candidate PCB  

## Known issues

* DOSBox's GUS emulation faithfully reproduces sample rate drop when going above 14 channels. I've implemented a resampler using Speex's resampling code, but it's not working well
* The GPIO header does not give enough clearance for the Raspberry Pi when plugged directly in via straight headers. A ribbon cable must be used instead, or a pair of right-angle headers
* There might not be enough GPIO pins to handle proper DMA
* The I2S GPIO pins are in the middle of the address lines, preventing the use of a high quality external DAC and preventing use of CM4 or Zero 2 modules.