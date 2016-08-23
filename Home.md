# Synthesis Wiki

## Things to set up environment


(by Aleś Bułojčyk) alex73mail at gmail.com 


Existing voice creation software is not user friendly at all. Below is
my notes about creating voice, step-by-step with exact commands. I hope it
will help somebody for create new voice.

But keep in mind, I created voice, but quality is far away from normal yet.
Looks like I made mistake in some parameters, or even skipped some required
step.

WBR, Alex.

# Voice creation


This is my notes about HTS voice creation.
It's not so simple process, because it requires many software, and most
software should be compiled from sources.
Voice creation depends on voice recognition. That's why we need to use
voice recognition software too.

## Useful links


Some demos, that can show possible quality of voice synthesis:
  http://www.cstr.ed.ac.uk/projects/festival/onlinedemo.html
  http://festvox.org/voicedemos.html

Some docs:
  http://htk.eng.cam.ac.uk/docs/docs.shtml

http://www.voxforge.org/home/dev/acousticmodels/linux/create/htkjulius/tutorial

Docs from MaryTTS:
  https://github.com/marytts/marytts/wiki/HMMVoiceCreation

https://github.com/marytts/marytts/wiki/VoiceImportToolsTutorial#step-by-step-procedure
# [Setting up the environment](Setting-up-the-environment)

# Voice compiling

## [SECyT Voice compiling](Secyt-voice-compiling)

If you don't have voices yet, you can use this [example data set](http://www.speech.cs.cmu.edu/cmu_arctic/packed/cmu_us_slt_arctic-0.95-release.tar.bz2).

1. Put audio files into `$HOME/voice/data/wav`, text into `$HOME/voice/data/txt.done.data`

2. Run MaryTTS server in the separate window:

I'm not sure why he added that path
```
cd $HOME/voice/sources/marytts/target/marytts-5.2-SNAPSHOT/bin
#PATH=/voice/soft/java/bin:$PATH 
./marytts-server
```
3. Run voice conversion:

```
cd $HOME/voice/sources/marytts/target/marytts-builder-5.2-SNAPSHOT/bin;

# PATH=$PATH::/voice/soft/praat:/voice/sources/speech_tools/main/:/voice/soft/hts/bin:/voice/soft/hts_engine/bin:/voice/soft/SPTK/bin:/voice/sources/marytts/lib/external/ehmm/bin
./voiceimport.sh
```
4. Choose directory $HOME/voice/data

5. Set parameters (I tried russian voice elena compilation):

```
    db.marybase: ~/voice/sources/marytts
    db.estDir: ~/voice/sources/speech_tools/
    db.samplingrate: as in source files
    db.locale: ru
    HMMVoiceConfigure.dataSet      =  rusian_set_name
    HMMVoiceConfigure.speaker      =  elena
    HMMVoiceConfigure.lowerF0      =  80 (male=40,  female=80)
    HMMVoiceConfigure.upperF0     = 350 (male=280, female=350)
    HMMVoiceConfigure.freqWarp = 0.53
    HMMVoiceConfigure.sampfreq = 44100
    HMMVoiceConfigure.frameLen, frameShift (see
http://www.dfki.de/pipermail/mary-users/2012-April/001189.html)
    EHMMLabeler.ehmmDir    ~/voice/sources/marytts/lib/external/ehmm
```

6. Close UI, then start voiceimport.sh as in previous step. Check if
console contains "Reading external binaries config file
/voice/sources/marytts/lib/external/externalBinaries.config"

7. Run "PraatPitchmarker". Result : voice/pm/* files

8. Run "MCEPMaker". Result : voice/mcep/*.mcep files

9. Run "Festvox2MaryTranscripts". Result : voice/text/*.txt files
(converted from voice/txt.done.data)

Voice compiling: autolabeling
-----------------------------
If at any time you run into an error, check console for further information

10. Run "AllophonesExtractor". Result: voice/prompt_allophones/*.xml

11. Run "EHMMLabeler". Result: voice/ehmm/* files. See
https://github.com/marytts/marytts/wiki/HMMVoiceCreation for some details.
This step will process several hours.

12. Run "LabelPauseDeleter" (set threshold=10 in settings). Result:
voice/lab/*.lab

13. Run "PhoneUnitLabelComputer". Result: voice/phonelab/*.lab

14. Run "TranscriptionAligner". Result: voice/allphones/*.xml

15. Run "FeatureSelection". Result: voice/mary/features.txt

16. Run "PhoneUnitFeatureComputer": Result: voice/phonefeatures/*.pfeats

17. Run "PhoneLabelFeatureAligner". See console output - it should display
"0 problems"

As results of previous steps, you should have in your voice building
directory:

    phonefeatures directory
    phonelab directory
    mary/features.txt file
    $MARY_BASE/lib/external/externalBinaries.config


Voice compiling: voice training
-------------------------------

18. Run "HMMVoiceDataPreparation"

19. Run "HMMVoiceConfigure"

20. Run "HMMVoiceFeatureSelection". Result: mary/hmmFeatures.txt

21. Run "HMMVoiceMakeData"

22. Run "HMMVoiceMakeVoice". This step will process several hours.

23. Run "HMMVoiceCompiler". If this step finished with error, you need to
go to /voice/data/mary/voice-my_voice-hsmm, then edit pom.xml from 5.1.2 to
5.2-SNAPSHOT version, then compile manually by command "cd
/voice/data/mary/voice-my_voice-hsmm; JAVA_HOME=/voice/soft/java
/voice/soft/maven/bin/mvn install"


# Publishing the voice
Once the voice is compiled, follow the instructions in
[Publishing a Mary TTS voice](https://github.com/marytts/marytts/wiki/Publishing-a-MARY-TTS-Voice) to install the voice

By the ways, the instructions didn't work as expected. Some things I had to change:

- Add a name inside the `voice` tag
- Change `language` in the `depends` tag from `en` to `en-US`

The application failed silently to find the downloaded voice if these things not changed.


```xml
<?xml version="1.0" encoding="UTF-8"?><marytts-install xmlns="http://mary.dfki.de/installer">
  <voice gender="female" locale="en-US" name="" type="marytts.htsengine.HMMVoice" version="5.2-SNAPSHOT">
    <description>A female English general voice</description>
    <license href="http://mary.dfki.de/download/by-nd-3.0.html"/>
    <package filename="voice-my_voice-hsmm-5.2-SNAPSHOT.zip" md5sum="4d11f9da5dbba83d54ddaf246a6af40b" size="1151571">
      <location folder="true" href="http://mary.dfki.de/download/5.2-SNAPSHOT/"/>
    </package>
    <files>lib/voice-my_voice-hsmm-5.2-SNAPSHOT.jar</files>
    <depends language="en" version="5.2-SNAPSHOT"/>
  </voice>
</marytts-install>
```

moved to something like this:

```xml
<?xml version="1.0" encoding="UTF-8"?><marytts-install xmlns="http://mary.dfki.de/installer">
  <voice gender="female" locale="en-US" name="Voz de Ejemplo" type="HMMVoice" version="5.2-SNAPSHOT">
    <description>Mi voz de ejemplo</description>
    <license href="http://mary.dfki.de/download/by-nd-3.0.html"/>
    <package filename="voice-my_voice-hsmm-5.2-SNAPSHOT.zip" md5sum="4d11f9da5dbba83d54ddaf246a6af40b" size="1151571">
      <location folder="true" href="http://mary.dfki.de/download/5.2-SNAPSHOT/"/>
    </package>
    <files>lib/voice-my_voice-hsmm-5.2-SNAPSHOT.jar</files>
    <depends language="en-US" version="5.2-SNAPSHOT"/>
  </voice>
</marytts-install>
```


