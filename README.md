# Robot Hand

[English](#english) | [Nederlands](#nederlands)

## English

Robot Hand is a simulation of an Arduino-powered hand with tendons. Bend your fingers in front of your webcam and the robotic hand on the screen follows your movements.

You can also use it without a camera. Move individual fingers using the sliders, or choose one of the example hand poses.

### Getting started

Open the project folder in VS Code. You need Node.js 20 or later and an internet connection the first time to download the required files.

```sh
npm install
npm run bouwen
npm start
```

Open [localhost:8000](http://localhost:8000) in Chrome or Edge with WebGL enabled. Click **Camera starten** (Start camera) and grant access to your webcam.

If WebGL doesn't work, you can still move the fingers in demo mode.

### How do the fingers move?

The hand has five servos. Each servo pulls one tendon, causing the joints of that finger to bend together. When the tendon is released, the finger springs open.

The wrist is fixed. Fingers cannot move sideways, and individual joints cannot be controlled independently.

Each servo has an open and closed position. Moving between those positions takes time.

During webcam control, the simulation ignores small fluctuations. If your hand is out of view for longer than 280 ms, the robotic hand begins to open.

### What is being simulated?

The angles and speeds are example values. No Arduino is connected.

The simulation does not calculate grip force or power consumption, account for objects being grasped, or receive feedback from real sensors.

### From camera input to movement

MediaPipe provides 21 hand landmarks. The code uses those points to calculate how far each finger should close.

That movement corresponds to a servo angle. The simulated servo moves in small steps towards its target angle, and the finger on the screen follows it.

The current servo angle is displayed next to each slider.

### Project structure

| Folder | Contents |
| --- | --- |
| `app/` | Finger pose and servo angle calculations from camera measurements |
| `resources/` | Page and styling |
| `public/` | Controls, webcam and on-screen robotic hand |
| `scripts/` | Build and local server scripts |
| `tests/` | Calculation and input tests |

| File | Purpose |
| --- | --- |
| `resources/views/index.html` | Page buttons and text. |
| `resources/css/style.css` | Page styling. |
| `public/js/bediening.mjs` | Connects buttons and camera input to the robotic hand. |
| `public/js/camera.mjs` | Starts the webcam and loads MediaPipe. |
| `public/js/camerapunten.mjs` | Draws landmarks over the camera image. |
| `app/vingers.mjs` | Calculates finger positions using the landmarks. |
| `app/invoer.mjs` | Handles interruptions in camera tracking. |
| `app/servos.mjs` | Tracks the five servo angles and determines their movement and speed. |
| `public/js/robothand.mjs` | Renders the 3D hand model. |
| `public/js/canvas-hand.mjs` | Renders a fallback hand when 3D rendering is unavailable. |
| `tests/vingers.test.mjs` | Tests finger poses and movements, including tracking loss. |

Run tests with `npm test`.

After changing the source code, run `npm run bouwen` again and refresh the page.

### Sources and privacy

I use Google's [MediaPipe Hand Landmarker](https://github.com/google-ai-edge/mediapipe) for hand recognition. The `npm run bouwen` command downloads the official model and verifies the file.

The site also uses [Three.js](https://github.com/mrdoob/three.js). I used AI when writing the website code.

For servo and tendon mechanics, I consulted [Arduino Servo](https://docs.arduino.cc/learn/electronics/servo-motors/) and [Yale OpenHand](https://www.eng.yale.edu/grablab/openhand/). The simulation is not a copy of a specific model.

The website requests access only to your camera. Your microphone stays off. Camera footage is neither stored nor transmitted.

### Next step

For now, only the on-screen hand moves. I want to build a physical robotic arm and test whether I can control it using the same hand movements.

---

## Nederlands

Robot Hand is een simulatie van een Arduino-hand met trekdraden. Buig je vingers voor de webcam en je ziet de vingers van de robothand meebewegen.

Het kan ook zonder camera. Gebruik de schuifjes om zelf de vingers te bewegen of kies een van de voorbeeldhoudingen.

### Zelf starten

Open de projectmap in VS Code. Je hebt Node.js 20 of hoger nodig en de eerste keer een internetverbinding om de bestanden op te halen.

```sh
npm install
npm run bouwen
npm start
```

Open [localhost:8000](http://localhost:8000) in Chrome of Edge met WebGL ingeschakeld. Klik op **Camera starten** en geef de browser toegang tot je webcam.

Werkt WebGL niet? In de demostand kun je de vingers alsnog bewegen.

### Hoe bewegen de vingers?

De hand heeft vijf servo's. Elke servo trekt aan één draad, waardoor de gewrichten van die vinger samen buigen. Zodra de draad weer losser komt te staan, veert de vinger open.

De pols staat vast. De vingers kunnen niet zijwaarts bewegen en je kunt de gewrichten van een vinger niet apart bedienen.

Elke servo heeft een stand voor een open en een gesloten vinger. Het kost even tijd om van de ene stand naar de andere te bewegen.

Bij de bediening met de webcam negeert de simulatie kleine schommelingen. Blijft je hand langer dan 280 ms buiten beeld, dan begint de robothand zich te openen.

### Wat simuleer ik?

De hoeken en snelheden zijn voorbeeldwaarden. Er is geen Arduino aangesloten.

De simulatie berekent geen grijpkracht of stroomverbruik en houdt geen rekening met voorwerpen die de hand zou kunnen vastpakken. Ook krijgt de hand geen terugkoppeling van echte sensoren.

### Van camerabeeld naar beweging

MediaPipe geeft 21 meetpunten van je hand door. Aan de hand van die punten berekent de code voor elke vinger hoe ver die dicht moet.

Daar hoort een servohoek bij. De nagebootste servo beweegt in kleine stappen naar die hoek en de vinger op het scherm volgt de beweging.

Naast elk schuifje zie je de huidige servohoek.

### Waar staat wat?

| Map | Inhoud |
| --- | --- |
| `app/` | Berekeningen voor de vingerstanden en servohoeken op basis van camerametingen |
| `resources/` | De pagina en de opmaak |
| `public/` | De bediening, de webcam en de robothand op het scherm |
| `scripts/` | Scripts om de site te bouwen en de lokale server te starten |
| `tests/` | Tests voor de berekeningen en de invoer |

| Bestand | Wat doet het? |
| --- | --- |
| `resources/views/index.html` | Bevat de knoppen en teksten op de pagina. |
| `resources/css/style.css` | Bepaalt de opmaak van de pagina. |
| `public/js/bediening.mjs` | Koppelt de knoppen en de camera aan de robothand. |
| `public/js/camera.mjs` | Start de webcam en laadt MediaPipe. |
| `public/js/camerapunten.mjs` | Tekent de meetpunten over het camerabeeld. |
| `app/vingers.mjs` | Berekent de stand van je vingers aan de hand van de meetpunten. |
| `app/invoer.mjs` | Vangt onderbrekingen in het camerabeeld op. |
| `app/servos.mjs` | Houdt de vijf servohoeken bij en bepaalt hoe ver en hoe snel de servo's bewegen. |
| `public/js/robothand.mjs` | Tekent het 3D-model van de hand. |
| `public/js/canvas-hand.mjs` | Tekent een vervangende hand als 3D niet werkt. |
| `tests/vingers.test.mjs` | Test de vingerstanden en bewegingen, ook als het camerabeeld wegvalt. |

Met `npm test` voer je de tests uit.

Heb je de broncode aangepast? Voer dan opnieuw `npm run bouwen` uit en vernieuw de pagina.

### Bronnen en privacy

Voor de handherkenning gebruik ik het [MediaPipe Hand Landmarker-model van Google](https://github.com/google-ai-edge/mediapipe). Het commando `npm run bouwen` haalt het officiële model op en controleert of het bestand klopt.

De site gebruikt ook [Three.js](https://github.com/mrdoob/three.js). Bij het schrijven van de websitecode heb ik AI gebruikt.

Voor de werking van de servo's en trekdraden heb ik gekeken naar [Arduino Servo](https://docs.arduino.cc/learn/electronics/servo-motors/) en [Yale OpenHand](https://www.eng.yale.edu/grablab/openhand/). De simulatie is geen kopie van een specifiek model.

De site vraagt alleen toegang tot je camera. Je microfoon blijft uit. De camerabeelden worden nergens opgeslagen of naartoe gestuurd.

### Volgende stap

Voorlopig beweegt alleen de hand op het scherm. Ik wil een fysieke robotarm bouwen en testen of ik die met dezelfde handbewegingen kan besturen.
