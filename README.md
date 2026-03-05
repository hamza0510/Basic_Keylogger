# Educational Keylogger Simulation

## Overview

This project demonstrates how a basic keylogger works in a controlled and ethical environment. The script captures keyboard input locally and records each keystroke along with writing it to a log file.

The purpose of this project is to understand the potential risks associated with keystroke logging attacks and how such techniques can be detected and prevented in cybersecurity environments.

## Features

- Captures keyboard input using the pynput library
- Logs keystrokes to a local file
- Handles special keys such as Enter, Tab, Space, and Backspace
- Stops safely when the ESC key is pressed

## Technologies Used

- Python
- pynput library



## Usage

Run the script:

python keylogger.py

The program will start capturing keyboard input.

Press **ESC** to stop the keylogger.

All captured keystrokes will be saved in:

keylog.txt

## Security Risks of Keyloggers

Keyloggers are commonly used by attackers to steal sensitive information such as:

- Login credentials
- Credit card numbers
- Personal messages
- Corporate data

Understanding how keyloggers operate helps cybersecurity professionals detect and defend against such attacks.

## Ethical Use

This project is strictly for educational and research purposes. It should only be executed in controlled environments on systems you own or have permission to test.

Unauthorized use of keylogging software may violate privacy laws and ethical guidelines.