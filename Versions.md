## Versions

* 1.0
Initial version including:
    - Parallel processing using subprocesses
    - Automated video cropping to right half of the video (if needed)
    - Silence removal prior to audio processing (silent periods > 2 seconds)
    - Acoustic feature extraction using openSMILE
    - Automated transcription using Whisper
    - Semantic coherence calculation using lemmatization
    - Sentiment score calculation
    - Frequency of POS tags (Universal tags) and dependeny tags calculation
    - Punctuation and contraction removal
    - Facial movement analysis using OpenFace
    - Facial movement analysis for speaking vs non-speaking periods
    - Automated writing of output data into summary file

* 1.0 with GUI:
    - Added Graphical User Interface to start pipeline

* 1.1 with GUI
    - All POS features are normalized according to the total number of sentences
    - Added Penn Treebank POS Tags
    - Added frequency of first, second, and third person personal pronouns
    - Added min, max, and average OpenFace confidence score to summary output
    - Changed semantic similarity calculation using BERT
    - Modified silenceremoval parameter for more aggressive silence removal (> 2 seconds) from audio file for opensmile
    - Updated ffmpeg call to prevent error messages in Whisper log file (ffmpeg needs to be installed now instead of * - added to the path -> see documentation)
    - Updated UI file to version 1.1
    - Updated dictionary

* 1.2.1 with GUI
    - Added Silero Voice Activity Detection to pipeline
    - Updated GUI to integrate VAD option and new design
    - Added max sentence length as feature
    - Added min, max, and variance of semantic similarity as features

* 1.2.2 with GUI
    - Whisper timestamps extracting start and end timestamps for segments and/or words in transcripts using [whisper-timestamped](https://github.com/linto-ai/whisper-timestamped)

* 1.2.3 with GUI
    - Added interviewer analysis option -> if activated, interviewer audio and video will be analysed too
    - OpenFace will only extract gaze, pose, 3D landmarks, and action units
    - Log file is stored in directory with all participant folders