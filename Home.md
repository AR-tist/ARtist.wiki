# AR-Tist

<table>
  <tr>
    <td>
      <img src="https://github.com/AR-tist/ARtist/blob/main/assets/ARTIST3.png" width="300" height="300">
    </td>
    <td style="text-align:center; vertical-align:middle; text-align:center;">
      <b>AR-tist</b><br/>Play piano with your friends, anytime, anywhere, no instrument required.
    </td>
  </tr>
</table>


## About AR-tist

The "AR-tist" project aims to create a web platform that allows anyone to play piano and jam together in real-time, regardless of their musical background or access to physical instruments. By leveraging Augmented Reality (AR), MIDI conversion, and real-time multiplayer features, AR-tist breaks down the barriers to entry in the world of music making. 


This platform distinguishes itself with three core features

-  **Accessibility**

AR-tist eliminates the need for a physical piano with its AR piano feature. Users can simply use their webcam to experience playing a virtual piano through hand tracking technology. Additionally, users can opt to play with a computer keyboard or MIDI device for a more traditional playing experience.
-  **Ease of Use**

AR-tist replaces traditional sheet music with intuitive, visually engaging MIDI notes. This removes the need for users to learn how to read sheet music, making music more accessible to beginners. Additionally, AR-tist offers a unique MP3 to MIDI conversion feature, enabling users to play along to their favorite songs without having to search for sheet music.
-  **Social Interaction**

AR-tist fosters a collaborative and engaging environment through its real-time multiplayer feature. Users can invite friends to jam together, regardless of their location.

## Core Technologies

#### Backend

*   **MIDI Conversion (Music Transcription):** Extracts musical notes from audio files and converts them into MIDI format, enabling users to interact with their favorite songs in a novel way.
*   **Real-time Communication (Websocket, Node.js):** Facilitates seamless real-time interaction between multiple players during jam sessions, creating a collaborative and engaging experience.

#### Frontend

*   **2D Animation (Phaser, Javascript):** Powers the interactive and visually appealing MIDI note visualization, providing an engaging and intuitive way for users to follow along with the music.
*   **User Interface (React):** Enables a responsive and user-friendly web interface for navigating the platform and accessing its diverse features.

#### AR Piano

*   **Real-time 3D Hand Tracking (MediaPipe on Android):** Utilizes MediaPipe's BlazePalm model to accurately track hand movements and depth information, allowing users to interact with the virtual piano using their hands.

## Tech Stack

| Technology                  | Application | Backend | Model                         | Others |
| --------------------------- | ----------- | -------- | ------------------------------- | ------ |
| React                       | ✅            |          |                                 |        |
| Phaser.js                    | ✅            |          |                                 |        |
| JavaScript                  | ✅            | ✅        |                                 |        |
| Node.js                     |              | ✅        |                                 |        |
| Websocket                  |              | ✅        |                                 |        |
| MediaPipe (Hand Tracking) | ✅            |          | BlazePalm                      |        |
| Music Transcription Model   |              | ✅        | Onsets and Frames    |        |

## Team Members

| Name              | Role                                   | Github                                | Email                      |
| ----------------- | -------------------------------------- | ------------------------------------- | -------------------------- |
| 김지원 (Kim Jiwon) | MIDI Note, Piano Interface             | [https://github.com/zincyan](https://github.com/zincyan)       | tstnet3629@gachon.ac.kr  |
| 이아영 (Lee Ahyoung) | Design, Web Page                    |    [https://github.com/ah-o-ng12](https://github.com/ah-o-ng12)                                   | ahyoung12@gachon.ac.kr  |
| 변상연 (Byeon Sangyeon) | Phone Communication, Multiplay         | [https://github.com/ideawolf](https://github.com/ideawolf)    | jiakang@gachon.ac.kr    |
| 정민규 (Jeong Mingyu) | Multiplay, AR Input                  | [https://github.com/Jaezic](https://github.com/Jaezic)       | jkg7170@gachon.ac.kr    |
| 이준엽 (Lee Joonyeob) | MP3 to MIDI file conversion, AR Input | [https://github.com/joonyeoblee](https://github.com/joonyeoblee) | donggak0617@gachon.ac.kr | 
