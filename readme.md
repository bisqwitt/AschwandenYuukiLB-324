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

Erklären Sie hier, wie Sie das Passwort aus Ihrer lokalen `.env` auf Azure übertragen.
