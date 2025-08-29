# OIBSIP_Python_Task1: Voice Assistant

## Overview

This project is a simple voice assistant created as part of the Oasis Infobyte Python Programming Internship. The voice assistant can perform basic tasks based on voice commands, such as telling the current time and searching the web.

## Project Objective

The main objective of this project was to build a foundational voice assistant application to gain practical experience with speech recognition and text-to-speech technologies in Python. It demonstrates the ability to handle user voice input, process it, and generate a spoken response.

## Tools and Technologies Used

- **Python**: The core programming language used for the project.
- **`SpeechRecognition`**: A Python library for performing speech recognition. It listens to the microphone and converts spoken words into text.
- **`pyttsx3`**: A Python text-to-speech library that converts text into audible speech.
- **`datetime`**: A built-in Python module to get and format the current date and time.
- **`pywhatkit`**: A Python library used for a simplified way to perform web searches and open YouTube videos.

## Steps Performed

1.  **Environment Setup**: Installed all required libraries using `pip`.
2.  **Voice Recognition**: Implemented the `takecommand()` function to listen to the user's voice and convert it into a string.
3.  **Text-to-Speech**: Developed the `speak()` function to enable the assistant to respond verbally.
4.  **Task Automation**: Added conditional logic (`if/elif`) to process user queries.
    -   Handled commands like "time" to tell the current time.
    -   Used `pywhatkit` to search the web for user queries.
    -   Included basic conversation commands like "hello".
5.  **Main Loop**: Created a `while True` loop to keep the assistant running and continuously listening for commands.

## Outcome

The project successfully demonstrates a basic, functional voice assistant. It can accurately recognize simple voice commands, provide a spoken response, and perform predefined tasks, achieving the core objectives of the assignment.
