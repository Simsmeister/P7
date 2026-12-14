# Group 704 - P7 Semester Project

## Team Members
- **Simon Sand Andersen**
- **Tristan Samuel Alanne**
- **Frederik Larsen**
- **Emil Carstensen**

## Project Overview
This project is developed in Unity for Meta Quest 3 as part of our 7th semester project in Medialogy at Aalborg University Copenhagen. The topic is adaptive VR for shoulder rehabilitation.

The player follows a glowing line with the controller through three shoulder exercises: scaption, serratus reach and external rotation. Points, a multiplier, sound and colour feedback reward precise movement, and an adaptive coach (a small neural network) adjusts the range and speed of each exercise and arm in slow, bounded steps. The game was developed based on input from two physiotherapists and is intended as a supplement to physiotherapist-led rehabilitation for adults aged 18–35 with higher functional demands, such as returning to sport.

## Getting Started

### Prerequisites
- **Unity Version**: 6000.6.0f1
- **Packages**: Universal Render Pipeline 17.6.0, OpenXR 1.18.0, XR Hands 1.9.0
- **Hardware**: Meta Quest 3 in developer mode (for building to the headset)

### Installation
1. **Clone the Repository**
   - Clone the project directly from the GitHub repository:
     ```
     git clone https://github.com/<owner>/<repository>
     ```
   - Alternatively, download the ZIP file from the repository and unzip it.
   - Do not place the project in an iCloud-synced folder (such as the Mac Desktop), as this breaks the Android build.

2. **Open the Project in Unity**
   - Launch Unity Hub.
   - Click on `Open` and navigate to the directory where the project was cloned or unzipped.
   - Select the project folder and open it.
   - Open the scene `Assets/Scenes/P7.unity`.

### Running the Game
- **In the editor**: press Play. Without a headset, the game runs a desktop simulation (Space = A, R = B, mouse for the menu).
- **On the Quest 3**:
  1. Select `Tools > P7 > Switch to Quest Android`.
  2. Select `Tools > P7 > Build Quest APK`. The APK is written to `Builds/P7-Quest3.apk`.
  3. Install the APK on the headset, for example with Meta Quest Developer Hub or `adb install Builds/P7-Quest3.apk`.

### Tests
- `Tools > P7 > Run Checks` runs the automated checks of the game rules and the adaptive coach.
- `Tools > P7 > Run Play Mode Test` runs a full simulated session.

### Data
Each session is saved on the headset under an anonymous participant number. Recordings can be exported with `Tools > P7 > Export Quest Recordings`. Uninstalling the app deletes the saved sessions, so export the data first.

---

*Group 704*
