## Preparation
We use the 3TA scanner to run the experiment as it has MRI-safe microphone set up. 

### iLab and Scheduling
Scheduling the scanner is managed via iLab website (https://vumc.corefacilities.org/landing/54). If you are first time using iLab or if you haven't used iLab for a while, you need to find the core that manages 3TA. You need to see 'VUMC Institute of Imaging Science (VUIIS) - Human Imaging' core. 
<details>
<summary> See details on how to find the core </summary><br>

1. Click the hamburger menu button on top left<br>
2. Click 'Core Facilities'<br>
3. Once you're in, because we are VU-affiliated, not VUMC, in the 'View' dropdown menu, click 'Cores at Partner Institutions'<br>
4. Then scroll down to search for 'VUMC Institute of Imaging Science (VUIIS) - Human Imaging'<br>
5. The following page will show 'MRI: 3TA'. To gain better access in the future, you can click the heart button<br>
</details>


### Things to Bring
- Testing laptop (MacBook Air) and charger
- Adaptors (**USB-C Hub**) (Optional: USB-C to VGA, HDMI, Thunderbolt to VGA) 
- USB drive (for storing saved out audio files)
- Consent form + RedCap survey done ahead


### Getting Subject Ready in Scanner (Can overlap with what technicians do for us)
- Summarize task if necessary
- Give earplugs
- Set foot rest & blankets
- Set microphone & black button box (right hand for 7, 8)


## Hardware Layout
We will go over the main components that we need to setup for the experiment. Keep in mind the information below does not include the more sophisticated/complicated scanner stuff. We just want the microphone and button box correctly setup for the experiment. 

### Main Components
1. **Optoacoustics Microphone**: MRI-safe microphone
2. **FOMRI III+ System**: Optoacoustics 
3. **Video Source Screen**: manages what to display on experimenter monitors and participant rear monitor
4. **Windows PC**: for running OptiMRI software
5. **OptiMRI**: software (only Windows compatible) from Optoacoustics to get noise-cancelled audio
6. **Button Box**: used for recording keypress responses for PsychoPy
7. **Experimenter Laptop**: used for running the experiment code. Screen is displayed via the rear screen option

### Simple Layout
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/simplified_layout.jpg)
The image above shows a simplified layout to give you a better sense of how the environment is. It is divided into two areas: scanner room and experimenter area. 

1. **Button box to Experimenter Laptop**: This setup is pretty straightforward. There is a cable bundle tightly packed in a cable hose(?). Use the USB to connect to the laptop. It will now read in button box input as numbers. 
    - Left-hand white button box: 1, 2, 3, 4, 5 as inputs
    - Right-hand black button box: 6, 7, 8, 9, 0 as inputs (we use 7 for `True` and 8 for `False`)
<details><summary>See cable bundle picture</summary>
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/cablebundle.jpg)
</details>

2. **Microphone**: The microphone is connected through a hole in the wall that connects to the FOMRI box. The FOMRI (is assumed to do the noise-cancelling(?)) can actually play the noise-cancelled sound as the person speaks into the microphone. [(Read More)](https://github.com/vucml/cdcatmr/wiki/Setting-fMRI#FOMRI-III) In the rear of FOMRI, there are two white USB cables connecting to the Windows PC, which runs the OptiMRI software. The top USB enables the 'MAIN/REF' option in the OptiMRI, and the bottom USB enables the 'DSP/TTL' option. Then, we use the Windows PC to trigger when to record using the OptiMRI software.<br>
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/fomri_rear.jpg)
Picture above shows the rear part of the FOMRI box. The left side shows all the inputs like TTL, Main/REF. The two white USBS connect to the Windows PC.


## Hardware Setup
This part will go over some setting up and highlighting some functions of key components that were listed above.

### FOMRI III+
Make sure this box is turned on for use (power button is at the left rear side). Then it will light up in blue. This box is capable of noise-cancelling on live as the scanner is going and a participant is speaking to the microphone.
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/fomri.png)
There are two dials in the front side. The left dial controls the volume of the sound, and the right dial controls the degree of noise cancellation. 

### Video Source Screen
The touch screen is used to manage what to display on the Experimenter Monitors 1 and 2, and the participant monitor placed at the rear of the scanner room. 
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/mriscreen.jpg)

- **Windows** opens Windows computer (for recording software)
- **Aux/Laptop** opens your laptop screen (connected via VGA cable)
- **Rear Projector** shows the current screen to the rear screen in the scanner room for participant view<br>
*** you can switch back and forth between Windows and laptop view but switching back to Windows seem to take some time

### Experimenter Laptop
1. Connect VGA adaptor to experimenter laptop
2. Connect button box USB to experimenter laptop
3. Setup monitor preference (Main vs sub) if necessary
    - the testing laptop monitor needs to become the sub one
4. Open PsychoPy
5. Enable screen for subject view [(See how)](https://github.com/vucml/cdcatmr/wiki/Setting-fMRI#video-source-screen)

## Software OptiMRI Setup
First, login to the Windows computer using VU credentials. Open OptiMRI 3.2 software (possibly in the desktop directory). An ideal interface is displayed below:
![](https://github.com/jeon11/wiki-for-fmri-setup/tree/master/img/optimri_settings.png)
- The **Rec - press for start** button starts the recording, but we use 'auto' function so that the software starts auto recording when the TTL pulses start coming in from the scanner. 
- Make sure the top and bottom dropdown menus are both set to **Line In-N**. The N here depicts which USB port the Windows PC is connected to the FOMRI, so the number N does not matter as long as the dropdown menu is set to **Line In**. Other options in the dropdown menu are just built-in PC options, which are not for our scanner recording.
- Make sure all four red radio buttons are turned on. It means they are turned on to be recorded. 
- Make sure all four blue radio buttons are turned on. It will display the waveforms for each. 
- Sampling rate options are 8kHz and 16kHz. Let's use 16kHz for better quality. 
- Ignore DSP Update
- Root Dir default is set to the OptiMRI storage directory, where the software is saved. Leave as it is. 

### Setting Up the Auto Record Function
The auto record function enables the software to automatically record at the start of each functional run. It will stop recording once there are no TTL pulses coming in for 5 seconds.

There are changes that need to be made in the scanner TTL trigger setting. If using the default scanner setting, the TTL pulse seems to be too short that the software fails to catch every TTL pulse, resulting in auto function to detect multiple functional runs than actual (in our first subject, we had over 1000 audio files created from 8 functional runs).
 
In order to change the setting, we tell the technicians the following (the instructions are from Dr. Smith): 
> Technologist know how to make this modification, but will need to be reminded each time.
> 1. Open scan control parameters
> 2. Go to the Scan Tab
> 3. Sync external device duration should be changed (it’s about 1/3 down the page under the scan tab) to 1.05 ms (the default is 0.05ms). 
> 
> The key here is that your TR will be 1ms longer each TR to allow for the trigger to be elongated. 

### Resulted Files
There are total 4 audio files generated from each functional run. 
1. **Main**: Is the main audio file with lot of background noise
2. **Ref**: Is the second audio file with lot of background noise
3. **DSP_Out**: Is the actual noise cancelled audio (created from the two ref and main files)
<details><summary>See how much it actually cancels</summary>
The Google Speech API can pick up most of the words in the DSP audio file to covert them correctly to text, while it failed to recognize most of the words from either main or ref files. 
</details>

4. **TTL**: It will just contain the pulse sound in the audio file (this file is used to detect which scan number it is within the specific functional run)

## Running the Experiment Code
Once the machines are all setup properly and ready to run the `catFmri_scan.py` script: 
Running the code will prompt a small GUI for parameters. 
In the GUI, change mode to `Scan` if not. You may ignore the rest of the parameters as they are for test (emulator code). Running in scan mode tells the program that we are expecting pulses from the scanner.


----
### Misc Info
Wifi in scanner room: <br>
vumcguest // vumcguest (all lower case)

Dial for 3T'B' support (use the dial pad in the scanner room): 67253


### Microphone Support
Optoacoustics Ltd.

Moshav Mazor
73160 Israel

US Toll Free: +1 866-867-5029
Phone: +972 3-634-4488
Fax: +972 3-634-9292

Product inquiries:  sales@optoacoustics.com<br>
Support inquiries:  support@optoacoustics.com<br>
General inquiries:  info@optoacoustics.com