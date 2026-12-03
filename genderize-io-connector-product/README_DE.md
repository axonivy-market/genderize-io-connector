# Genderize.io Konnektor

Axon Ivy's [genderize.io](https://genderize.io) Konnektor gibt dir Zugang zu einer leistungsstarken API, die anhand des
Namens das wahrscheinliche Geschlecht dieses/r Namensträger:In ausgibt.

Dieser Konnektor unterstützt drei verschiedene Verwendungsmöglichkeiten:
- Eine einfache Bestimmung des Geschlechtes anhand des Namens
- eine Batch-Nutzung für bis zu 10 Namen auf einmal
- und eine Klassifizierung des Geschlechts im Kontext eines bestimmten Landes (z.B. ist "Andrea" in Deutschland meistens weiblich, in Italien meistens männlich konnotiert).


## Demo

Mit diesem Konnektor wird ein Demo-Prozess installiert, der einen einfachen Anwendungsfall zeigt:
Er bestimmt das Geschlecht einer Person und trägt die Anrede automatisch in die Prozessdaten ein.

API-Aufruf

![gender-request](images/genderRequestInscribe.png)

Ergebnis-Mapping

![gender-response](images/genderResponseInscribe.png)

Beispiel: Eingabeformular

![form-in](images/genderDialogIn.png)

Beispiel: Ergebnisformular

![from-result](images/genderDialogResult.png)
