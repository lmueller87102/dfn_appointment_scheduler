### Parser zur Generierung einer Terminübersicht

**input**: Exportierte .csv vom DFN-Terminplaner + optional .pdf aus vorherigem Export \
**output**: Übersichtstabelle als PDF

#### Ausführung

`python -m venv .venv` --> erstes Mal \
`source .venv/bin/activate` --> bei jedem Neustart des Terminals \
`pip install -r script/requirements.txt` \
`python3 script/generate_schedule.py -n ANZAHL_DER_SZENARIOS_PRO_PERSON -fn "dateiname.csv" [--keep-prev-ids]`

Mit `--keep-prev-ids` werden Personen-IDs anhand der E-Mail-Adresse aus der zuletzt geänderten PDF-Datei im `input`-Ordner übernommen. Neue Teilnehmende erhalten fortlaufende IDs.
