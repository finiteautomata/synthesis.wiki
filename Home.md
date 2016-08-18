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

## Installing the software


I used Ubuntu 15.04 32-bit desktop for voice compiling.

### 1. Prepare system

```
cd ~
mkdir $HOME/voice
sudo apt-get install mc libc6-dev-i386 libx11-dev libncurses5-dev git libx11-dev:i386 libx11-dev tcl-snack-dev sox g++
```

### 2. Compile HTS

* Download
 from
http://hts.sp.nitech.ac.jp/?Download to /voice/sources/
* Download
 from
http://htk.eng.cam.ac.uk/prot-docs/hdecode.shtml to /voice/sources/
* Download  from
http://htk.eng.cam.ac.uk/download.shtml to /voice/sources/

```
# I moved this to a github repository, so it is easier to download
# HTUSER=<yourhtkuser>
# HTPASS=<yourhtpass>
# wget http://hts.sp.nitech.ac.jp/archives/2.2/HTS-2.2_for_HTK-3.4.1.tar.bz2 --auth-no-challenge --user=$HTUSER --password=$HTPASS
# wget http://htk.eng.cam.ac.uk/ftp/software/hdecode/HDecode-3.4.1.tar.gz --auth-no-challenge --user=$HTUSER --password=$HTPASS
# wget http://htk.eng.cam.ac.uk/ftp/software/HTK-3.4.1.tar.gz --auth-no-challenge --user=$HTUSER --password=$HTPASS

cd $HOME/voice/
mkdir sources
cd sources
mkdir hts


wget https://github.com/finiteautomata/synthesis/raw/master/downloads/HTS-2.2_for_HTK-3.4.1.tar.bz2
wget https://github.com/finiteautomata/synthesis/raw/master/downloads/HDecode-3.4.1.tar.gz
wget https://github.com/finiteautomata/synthesis/raw/master/downloads/HTK-3.4.1.tar.gz

tar xf HTK-3.4.1.tar.gz
tar xf HDecode-3.4.1.tar.gz
tar xf HTS-2.2_for_HTK-3.4.1.tar.bz2 -C hts

cd htk

patch -f -p1 -d . < ../hts/HTS-2.2_for_HTK-3.4.1.patch
./configure --prefix=$HOME/voice/soft/hts

make all hdecode
make install install-hdecode
```

Result: files /voice/soft/hts/bin/H*

### 3. Compile hts_engine 1.05

```
# wget http://sourceforge.net/projects/hts-engine/files/hts_engine%20API/hts_engine_API-1.05/hts_engine_API-1.05.tar.gz

cd ~/voice/sources/
wget https://github.com/finiteautomata/synthesis/raw/master/downloads/hts_engine_API-1.05.tar.gz

tar xf hts_engine_API-1.05.tar.gz
cd hts_engine_API-1.05
./configure --prefix=$HOME/voice/soft/hts_engine
make
make install
```
Result: ~/voice/soft/hts_engine/bin/hts_engine

### 4. Install speech tools


```
cd $HOME/voice/sources/
wget http://festvox.org/packed/festival/2.4/speech_tools-2.4-release.tar.gz
tar xf speech_tools-2.4-release.tar.gz
cd speech_tools
./configure
make
make test
```
Result: latest command should show “Test OK”

### 5. Install Festvox

```
cd ~/voice/sources
wget http://festvox.org/festvox-2.7/festvox-2.7.0-release.tar.gz
tar xf festvox-2.7.0-release.tar.gz
cd festvox/
./configure && make
```


### 6. Install Festival

```
cd $HOME/voice/sources/

wget http://festvox.org/packed/festival/2.4/festival-2.4-release.tar.gz
tar xf festival-2.4-release.tar.gz
cd festival/
./configure
make
```

### 7. Install SPTK
```
cd $HOME/voice/sources/
wget http://downloads.sourceforge.net/sp-tk/SPTK-3.4.1.tar.gz
tar xf SPTK-3.4.1.tar.gz
cd SPTK-3.4.1/
./configure --prefix=$HOME/voice/soft/SPTK
make
make install
```
Result: files /voice/soft/SPTK/bin/*

### 8. Install Praat

Be careful. Praat 6 is not compatible with the current version of Mary TTS. Download 

```
mkdir $HOME/voice/soft/praat
cd $HOME/voice/soft/praat

wget https://github.com/praat/praat/releases/download/v5.4.22/praat5422_linux64.tar.gz

tar xf praat5422_linux64.tar.gz
rm praat5422_linux64.tar.gz
```

### 9. Install JDK to /voice/soft/java


Note: you may have other JDK version.

### 10. Install maven

### 11. MaryTTS

```
cd $HOME/voice/sources/
git clone https://github.com/marytts/marytts.git 
git checkout 65ee75ee8473e0d65853b0f8ccac1582ea0cb783
cd marytts/lib/external/ehmm
make
cd ..

# If you are *not* in Ubuntu, check where you should put this instead of .bashrc
echo 'export PATH="$PATH:$HOME/voice/soft/hts/bin:$HOME/voice/soft/hts_engine/bin:$HOME/voice/soft/SPTK/bin:$HOME/voice/sources/marytts/lib/external/ehmm/bin:$HOME/voice/soft/praat"' >> ~/.bashrc

./check_install_external_programs.sh -check
```

Result: externalBinaries.config. Check should display all OK.

```
    cd $HOME/voice/sources/marytts
    #JAVA_HOME=/voice/soft/java 
    mvn install
```
Result:
/voice/sources/marytts/target/marytts-builder-5.2-SNAPSHOT/bin/voiceimport.sh

# Voice compiling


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


