import datetime
import subprocess
import webbrowser

voice_ok = True  # switches to False automatically if Windows blocks voice input

LISTEN_SCRIPT = """
Add-Type -AssemblyName System.Speech
$r = New-Object System.Speech.Recognition.SpeechRecognitionEngine
$r.LoadGrammar((New-Object System.Speech.Recognition.DictationGrammar))
$r.SetInputToDefaultAudioDevice()
$res = $r.Recognize([TimeSpan]::FromSeconds(6))
if ($res) { Write-Output $res.Text }
"""


def speak(text):
    print("Jarvis:", text)
    safe = text.replace("'", "")
    subprocess.run(
        [
            "powershell",
            "-NoProfile",
            "-Command",
            "Add-Type -AssemblyName System.Speech; "
            "(New-Object System.Speech.Synthesis.SpeechSynthesizer)"
            f".Speak('{safe}')",
        ],
        capture_output=True,
        check=False,
    )


def listen():
    global voice_ok
    if voice_ok:
        print("Listening... (speak now)")
        result = subprocess.run(
            ["powershell", "-NoProfile", "-Command", LISTEN_SCRIPT],
            capture_output=True,
            text=True,
        )
        if result.returncode != 0 or result.stderr.strip():
            print("Voice input is not available on this PC. Switching to typing.")
            print(result.stderr.strip()[:300])
            voice_ok = False
        else:
            return result.stdout.strip().lower()
    return input("Type your command: ").strip().lower()


def handle(command):
    if "exit" in command or "stop" in command or "goodbye" in command:
        speak("Goodbye.")
        return False
    elif "open youtube" in command:
        speak("Opening YouTube")
        webbrowser.open("https://youtube.com")
    elif "open google" in command:
        speak("Opening Google")
        webbrowser.open("https://google.com")
    elif "open notepad" in command:
        speak("Opening Notepad")
        subprocess.Popen("notepad.exe")
    elif "open calculator" in command:
        speak("Opening Calculator")
        subprocess.Popen("calc.exe")
    elif "play" in command:
        query = command.replace("play", "").replace("on youtube", "").strip()
        speak(f"Searching YouTube for {query}")
        webbrowser.open(f"https://www.youtube.com/results?search_query={query}")
    elif "search" in command:
        query = command.replace("search for", "").replace("search", "").strip()
        speak(f"Searching Google for {query}")
        webbrowser.open(f"https://www.google.com/search?q={query}")
    elif "time" in command:
        speak("The time is " + datetime.datetime.now().strftime("%I:%M %p"))
    elif "date" in command:
        speak("Today is " + datetime.datetime.now().strftime("%A, %d %B %Y"))
    else:
        speak("Sorry, I do not know that command yet.")
    return True


def main():
    speak("Jarvis online.")
    running = True
    while running:
        command = listen()
        if not command:
            continue
        print("You:", command)
        running = handle(command)


if __name__ == "__main__":
    main()
