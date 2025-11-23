Talkopedia Assistant - Hands‑Free Wikipedia Reader

➡️ Project summary :-

Talkopedia is a small Python application that lets users search Wikipedia just by speaking, then listens to the answer instead of reading it on screen. The program captures voice commands, converts them to text, queries Wikipedia for a short summary, speaks the result aloud, and can optionally store that summary in a local text file for later review. The idea is to make getting information easier for people who prefer voice interaction or cannot use a keyboard and mouse comfortably.

➡️ Overview :-

The goal of Talkopedia is to provide a minimal, voice‑first interface for accessing information without using a keyboard or mouse. It is especially useful for users who prefer hands‑free interaction or have difficulty typing, because all major actions—searching, confirming saves, and exiting—are done with spoken commands. The assistant focuses on short Wikipedia summaries so that answers are fast to obtain and easy to listen to.

➡️ Features :-

Voice‑driven search: Uses the system microphone to listen for a spoken query phrase that includes the word “wikipedia”.

Time‑aware greeting: Greets the user differently in the morning, afternoon and evening based on the current system time.

Wikipedia summaries: Retrieves concise descriptions of the requested topic instead of full articles.

Offline text‑to‑speech: Uses an installed speech engine to read summaries out loud without needing an internet connection for TTS.

Optional saving to file: After each successful search, asks whether the summary should be appended to a log file.

Continuous interaction: Repeats the process in a loop until the user says a termination keyword.

Basic error resilience: Handles missing Wikipedia pages, general lookup failures and file‑write issues without crashing.

➡️ Technology Stack :-

Libraries Used

pyttsx3 : Offline TTS (Text‑to‑Speech) engine used for generating audio output from text. It allows the script to speak summaries even when there is no network connection.

speech_recognition : Library responsible for converting microphone audio into text. It uses an online speech‑to‑text service to interpret what the user says.

Wikipedia : Python wrapper around the Wikipedia API. It provides functions to query topics and retrieve article summaries in a simple way.

datetime : Standard Python module that delivers the current date and time, which is used to decide which greeting to speak at startup.

➡️ Installation & Setup :-

Clone the Repository:

git clone [https://github.com/aciorip/Talkopedia](https://github.com/aciorip/Talkopedia)
cd Talkopedia


Install Dependencies:

Install the required packages

Before running the project, make sure the necessary Python modules are available in your environment. Use the following command to pull in all third‑party dependencies:

pip install pyttsx3 wikipedia SpeechRecognition

If the microphone interface fails because the PyAudio module is missing or cannot be built, install PyAudio separately. On many systems this is easiest by downloading a matching .whl file and installing it, or by running:

pip install pyaudio

Depending on your operating system, you may also need to install additional audio or compiler tools before PyAudio will install successfully.

➡️ Run the Application :-

python main.py


➡️ Code Structure & Logic :-

Initialization

At the top of the script, the required modules are imported and the TTS engine is prepared:

The SAPI5 engine is initialized on Windows to access system voices.

The script obtains the list of available voices and sets a default voice (typically the first one) so that output is consistent each time the program runs.

Core Functions

speak(text)

Input: A string containing the message to be spoken.

Purpose: Sends the text to the pyttsx3 engine, which queues it and plays it through the system’s speakers.

Behavior: The function blocks until speaking is done, preventing overlapping audio.

2.  wishMe()

Logic: Retrieves the current hour using datetime.datetime.now().hour.

Conditions:

	Hour in `

3.  takecommand()

Setup : Creates a Recognizer instance from speech_recognition and Opens the system microphone in a context manager.

Logic:

	Adjusts pause_threshold so the user can pause briefly without cutting off speech.

	Listens to the microphone and records an audio sample.
	
	Uses recognize_google with a chosen language code (for example, 'en-IN') to convert audio to text.

Error Handling : If recognition fails or an exception occurs, prints a short message and returns "None" instead of raising an error.

Main Loop Logic

The main behavior of the assistant is driven by a while True: loop that runs until the user explicitly asks to stop.

The script calls takecommand() to capture the user’s voice as text and normalizes it to lowercase.

If the word "wikipedia" appears in the recognized text, the script treats the rest of the phrase as the search topic.

It strips the keyword "wikipedia" from the query string, trims whitespace, and then passes the topic to the Wikipedia API to get a short summary (for example, the first 5 sentences).

When a summary is successfully retrieved, the program:

	Speaks an introductory phrase such as “According to Wikipedia,”

	Prints the summary on the terminal

	Speaks the summary using the TTS engine

	Stores the summary in a variable (last_result) for possible saving to a file

After this, the assistant asks if the user wants to save the current summary, and later whether they want to perform another search or terminate the session.


➡️ Error Handling :-

The codebase implements multiple exception handlers for stability:​

wikipedia.exceptions.PageError: Manages requests for non-existent Wikipedia pages​

File Operation Errors: Manages permission issues and invalid file paths during write operations

General Exception Handling: Catches disambiguation errors when search terms match multiple pages​


➡️ Example Workflow :-

Scenario: Searching for information about "Python programming language"

User speaks: "Python programming language wikipedia"​

System removes "wikipedia" keyword, isolating "Python programming language"​

Wikipedia API returns 5-sentence summary about the programming language​

Assistant reads summary aloud covering language features and history​

System prompts for file storage confirmation​

Upon "Yes copy" response, content appends to wiki_summary.txt​

Loop continues for additional searches until "Terminate" command