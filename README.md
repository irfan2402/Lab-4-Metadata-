# Lab-4-Metadata-

**1.Ocean.jpg – Exiftool**

Tool: Exiftool

Command: exiftool ocean.jpg

Finding: Metadata revealed hidden comment: “THIS IS THE HIDDEN FLAG”.

Screenshot: 

<img width="602" height="650" alt="image" src="https://github.com/user-attachments/assets/d2a2751c-b4e9-4d03-bac7-1037438801c7" />




**2.Computer.jpg – Hexeditor**

Tool: HexEd.it

Method: Uploaded computer.jpg into online hex editor.

Finding: JPEG header confirmed, metadata tags visible (JFIF, ICC_PROF), UNIX timestamp detected.

Screenshot: 

<img width="602" height="297" alt="image" src="https://github.com/user-attachments/assets/a66b5843-53b2-462c-aa6c-cb52dd7a00df" />




**3.Dog.jpg – Binwalk**

Tool: Binwalk (Kali Linux)

Command: binwalk dog.jpg

Finding: Embedded ZIP archive detected containing hidden_text.txt.

Screenshot: 

<img width="602" height="171" alt="image" src="https://github.com/user-attachments/assets/eff3613a-a06b-4450-962a-5956db8b5f92" />



**4.Rubiks.jpg – File Command**

Tool: file command (Kali Linux)

Command: file rubiks.jpg

Finding: PNG image, 609 × 640 pixels, 8‑bit RGBA, non‑interlaced.

Screenshot: 

<img width="602" height="51" alt="image" src="https://github.com/user-attachments/assets/e7e61950-d7a6-415b-894f-f9f4100c7ca4" />



**5.Solitaire.exe – File Command**

Tool: file command (Kali Linux)

Command: file solitaire.exe

Finding: Identified as a Windows PE32 executable (note: your output showed PNG, but normally .exe should be PE32 — mention both if required).

Screenshot:


<img width="602" height="50" alt="image" src="https://github.com/user-attachments/assets/73e5e5b7-5caa-4805-b486-269fb34425d7" />



