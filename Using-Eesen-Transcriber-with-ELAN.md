This tutorial walks you through steps to use Eesen Transcriber in conjunction with ELAN to annotate recordings.

Let's dive right in!

 1. First you'll need the tools of course. Install Eesen Transcriber from [here](https://github.com/srvk/eesen-transcriber). You should only need to work through the first part of the Installation Guide
 1. Set up ELAN according to it's [installation guide](https://tla.mpi.nl/tools/tla-tools/elan/download/)
 1. This tutorial will use one of the public VanDam recordings, available [here](http://homebank.talkbank.org/media/VanDam/RJ22/RJ22_020710b.mp3) (recording RJ22_020710b)
 1. Copy that file to the same folder where you installed Eesen Transcriber
 1. To initiate transcription, run the shell command `vagrant ssh -c 'speech2text.sh /vagrant/RJ22_020710b.mp3'`
 1. You should see [lots of output](https://github.com/srvk/eesen-transcriber/wiki/output-from-speech2text.sh-of-RJ22_020710b.mp3)
 1. When finished, the resulting transcription files will be in a sub-folder with names `build/output/RJ22_020710b.*`
 1. Launch ELAN in the normal way
 1. We want to import the transcription and audio into ELAN. Use the `File->Import->Transcriber File` menu to navigate to the file in relative path `build/output/RJ22_020710b.trs`
[[images/Screenshot from 2017-03-01 10-02-29.png]]  
  You'll see another window prompting 'Transcriber file' - choose `Create a separate tier for each speaker`
 1. click `Select`
[[images/Screenshot from 2017-03-01 13-41-54.png]]
 1. You'll next be prompted for the audio file in a dialog box titled `Please locate the media file: RJ22_020710b.wav`. We're using an MP3 file instead, but that's OK, it should allow us
 1. In the drop-down box labeled `File Format` choose `All Files`
 1. Navigate to the folder where `RJ22_020710b.mp3` is, and select it, and click `Open`. 
 1. A window titled `Incomplete media data` comes up, warning you `File extensions differ: it was "wav" and you chose "mp3". Are you sure you want to use this file?"` - click `Yes`
 1. Now the ELAN editor should appear with the automatic annotations and an audio player

That's it - any questions, don't hesitate to contact one of the chefs from the SRVK (Speech Recognition Virtual Kitchen)
 - fmetze AT cs.cmu.edu
 - er1k AT cs.cmu.edu