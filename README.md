HideStream:

Overview:
HideStream is a Python desktop application for securely hiding secret messages in text, images, audio, and video files using steganography combined with AES encryption. The tool provides an intuitive graphical interface for encoding and decoding hidden messages in popular file formats, making it useful for privacy-focused communication and data protection.

Project Structure:

hide_stream/
│
├── HideStream.py           # Main Tkinter application with all steganography/encryption logic
├── audio.wav               # Sample input audio file
├── audio_out.wav           # Output audio file (with/after hiding)
├── image.jpg               # Sample input image file
├── image_out.png           # Output image file (with/after hiding)
├── text.txt                # Sample input text file
├── text_out.txt            # Output text file (with/after hiding)
├── video.avi               # Sample input video file
├── video_out.avi           # Output video file (with/after hiding)


Technologies Used:

Python
Tkinter (GUI)
PyCryptodome (AES encryption)
NumPy, wave (audio processing)
OpenCV (image/video processing)

Features:

Steganography for text, images (PNG, JPG), audio (WAV), and video (AVI, MP4)
AES symmetric encryption of hidden messages with user-supplied password
Simple file selection and saving via graphical dialogs
GUI-driven encode and decode workflows

Model Workflow:

Data selection from supported file types
GUI-based input for message and password
Encoding (hiding and encrypting) secret message in chosen file
Decoding to recover messages using password
Error handling for file types, password mismatches, and data size

How to Run:
Clone this repo

Install dependencies

text
pip install pycryptodome numpy opencv-python
Run the application

text
python HideStream.py
Use the GUI to select media type, encode or decode, choose files, and input secrets/passwords.

Results:
HideStream reliably hides and recovers encrypted data across text, image, audio, and video files, supporting privacy needs for a variety of use cases.
