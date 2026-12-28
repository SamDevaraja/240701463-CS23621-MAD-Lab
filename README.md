# 240701463-CS23621-MAD-Lab

Mobile Application Development Laboratory (`CS23621`) repository containing Android experiments, source code, and lab implementations.

## Course & Student Details

| Field | Details |
| :--- | :--- |
| Student | Sam Devaraja J |
| Register Number | `2116240701463` (`240701463`) |
| Course | `CS23621` — Mobile Application Development Laboratory |
| Department | Computer Science and Engineering |
| Institution | Rajalakshmi Engineering College, Chennai |

---

## Experiments

| # | Experiment | Core Android APIs / Concepts |
| :---: | :--- | :--- |
| 01 | Change text font and color dynamically and display a Toast message on button click | `TextView`, `Button`, `Typeface`, `Toast` |
| 02 | Scientific calculator (`+`, `*`, `/`, `=`, `cos`, `sin`, `tan`, `pow`, `sqrt`, `log`, `ln`, `mod`) | `java.lang.Math`, `GridLayout`, input parsing |
| 03 | Draw circle, ellipse, rectangle, and text using graphical primitives | `Canvas`, `Paint`, custom `View` |
| 04 | Combine two activities — *Student Basic Details* (`name`, `age`, `address`) and *Student Mark* (`marks`, `total`, `grade`, `status`) — on a single screen | `Fragment`, `FragmentManager`, `FragmentTransaction` |
| 05 | SQLite database `Student(Name, roll_no, Marks)` supporting Insert, Update, Delete, and View operations | `SQLiteOpenHelper`, `SQLiteDatabase`, `Cursor` |
| 06 | Validate *Username* and *ID* fields (non-empty, alphabets-only name, 4-digit numeric ID) | `EditText`, input validation |
| 07 | Retrieve current latitude and longitude and convert coordinates to an address | `LocationManager`, `Geocoder`, runtime permissions |
| 08 | Write student name and marks to external storage (SD card) as a text file | External storage I/O, file streams |
| 09 | Display an alert dialog when the device receives an incoming SMS | `BroadcastReceiver`, `Telephony.Sms`, `AlertDialog` |
| 10 | Set an alarm with a 10-minute snooze cycle | `AlarmManager`, `PendingIntent`, `BroadcastReceiver` |
| 11 | Display telephony service information 30 seconds after a button click | `TelephonyManager`, `Thread`, `Handler` |
| 12 | Display ICC World Cup cricket scores with automatic updates via an RSS feed | RSS / XML parsing, networking, periodic refresh |
| 13 | Send and receive SMS and Email | `SmsManager`, `Intent` (`ACTION_SEND`), receivers |
| 14 | Text-to-Speech (TTS) and Speech-to-Text (STT) | `TextToSpeech`, `RecognizerIntent` |
| 15 | Capture an image using the camera and display it in an `ImageView` | Camera `Intent`, `ActivityResultLauncher`, `ImageView` |

---

## Repository Structure

```text
240701463-CS23621-MAD-Lab/
├── README.md
├── exp-01-font-color-toast/
├── exp-02-scientific-calculator/
├── exp-03-graphics-primitives/
├── exp-04-student-fragments/
├── exp-05-sqlite-student-crud/
├── exp-06-input-validation/
├── exp-07-location-geocoder/
├── exp-08-sdcard-writer/
├── exp-09-sms-alert-dialog/
├── exp-10-alarm-snooze/
├── exp-11-telephony-thread/
├── exp-12-cricket-rss/
├── exp-13-sms-email/
├── exp-14-tts-stt/
└── exp-15-camera-imageview/
