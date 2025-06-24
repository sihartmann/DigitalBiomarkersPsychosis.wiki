## INSTALLATION
- Download latest release ([here](https://github.com/sihartmann/DigitalBiomarkersPsychosis/releases/tag/v1.2_GUI)) and extract content to your preferred destination.

## REQUIREMENTS
- OpenFace (tested with v2.2.0): Download [here](https://github.com/TadasBaltrusaitis/OpenFace/releases/tag/OpenFace_2.2.0)
- Whisper (tested with r136): Download the standalone version [here](https://github.com/Purfview/whisper-standalone-win/releases/tag/Whisper-OpenAI)
- ffmpeg (tested with version 2024-03-11-git-3d1860ec8d-full_build-www.gyan.dev): Download [here](https://www.gyan.dev/ffmpeg/builds/)

## SET-UP
- Place OpenFace and Whisper folders into the extracted folder.
- Follow installation of ffmpeg by adding ffmpeg to the Windows PATH (see ‘Advanced system settings’ -> ‘Environment Variables’ -> ‘System Variables’ -> ‘Path’)
- Create a folder for every participant. The name of this folder will be the subject's ID. Each folder must contain the following files, e.g. downloaded from HIPAA zoom.
    - A file ending with ‘1.mp4’ or ‘1.m4a’ indicating the interviewer audio stream, e.g. when downloaded from HIPAA Zoom [date and time of the interview]_Recording_separate1.mp4
    - A file ending with ‘2.mp4’ or ‘2.m4a’ indicating the participant audio stream, e.g. when downloaded from HIPAA Zoom [date and time of the interview]_Recording_separate2.mp4
    - A file including ‘gvo’ and ending on ‘.mp4’ indicating the recorded video, e.g. when downloaded from HIPAA Zoom [date and time of the interview]_Recording_gvo_1280x720.mp4
    - If interviewer analysis and no video cropping activated: A file including ‘interviewer and ending on ‘.mp4’ indicating the recorded interviewer video, e.g. [date and time of the interview]_Recording_interviewer.mp4

- Do not rename these files. If you don't have either video or audio from the recording, you can still run the pipeline, however the output will be reduced.
- If your recordings are not from HIPAA zoom, you will need to rename the files to match the above format.
- Place the folders of all subjects in the same directory

## USAGE

Start interface either by using PowerShell
```bash
.\digital_biomarkers.exe
```
or by double-clicking the biomarker_pipe.exe file.

![GUI Design](https://github.com/sihartmann/DigitalBiomarkersPsychosis/blob/main/figures/DigBio_GUI.png)

Select path to interviews folder and specify all other parameters with the dropdown menu.
- Mode: Run only audio, video or both
- Verbosity: 4 for more detail, 1 and 2 for minimal detail.
- Overwrite old results: Start pipeline from scratch. Will delete all previously generated files, so use with caution.
- Interviewer: Analyse interviewer data in addition to participant data
- Skip video cropping: Check if not using HIPAA zoom. You may need to crop videos manually to only show one person.
- Whisper model: Select different sized models for transcription.
- VAD: Select Voice Activity Detection mode - 'None' for no detection, 'VAD' for Voice Activity Detection, or 'Both' for high level audio results on only speech parts and low level information on whole audio.
- Whisper timestamps: Select Whisper timestamp mode - 'None' for no timestamps, 'Segment' for start and end timestamps of segments such as sentences or phrases, or 'Words' for start and end timestamps of words.

The popup window will close once the pipeline has finished.