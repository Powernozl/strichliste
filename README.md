# Strichliste

Installierbare Web-App: ein Punkt pro Tag für weniger Social Media und kein Handy im Bett.

- App: https://powernozl.github.io/strichliste/
- `index.html`: die ganze App
- `sw.js`, `manifest.webmanifest`, `icons/`: Installation und Offline-Start
- `version.txt`: bei jeder Änderung zusammen mit `APPV` in `index.html` und `V` in `sw.js` hochzählen, dann erscheint in der App „Neue Version“

Zugang nur mit Code. Er ist das Passwort eines eigenen Kontos im Firebase-Projekt von Offseason und wird dort geprüft, er steht nicht in diesem Repository. Die Einträge liegen unter `data/users/<uid>/sl-*` und sind nur mit dem Code lesbar.
