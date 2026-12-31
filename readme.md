# LB 324

## Aufgabe 2

Nach dem Klonen des Repositories müssen die Abhängigkeiten und die Git-Hooks einmalig installiert werden:

```bash
python -m pip install -r requirements.txt
python -m pip install pre-commit==4.3.0
python -m pre_commit install --hook-type pre-commit --hook-type pre-push
```

Bei jedem Commit werden die geänderten Python-Dateien automatisch mit Black formatiert.

Bei jedem Push werden alle Tests mit pytest ausgeführt. Falls ein Test fehlschlägt, wird der Push abgebrochen.

## Aufgabe 4

URL: https://aschwandenyuukilb-324-c6hrarg7ejggchga.spaincentral-01.azurewebsites.net/

Um das Passwort auf Azure zu übertragen:

1. App Service in Azure öffnen
2. Settings -> Enviroment variables
3. Falls vorhanden, die Variable PASSWORD öffnen oder eine neue Variable PASSWORD erstellen.
4. Das Passwort als Value eintragen.
5. Die Änderungen speichern.
