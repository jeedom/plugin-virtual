# Virtuelles Plugin

Das Plugin **Virtuel** ermöglicht die Erstellung virtueller Geräte und virtueller Befehle.

In dieser Dokumentation bezeichnen wir ein von diesem Plugin erstelltes Gerät als **virtuelles Gerät**.

Ein virtuelles Gerät kann für folgende Zwecke nützlich sein:

- die Informationen und/oder Aktionen mehrerer physischer/virtueller Geräte in einem einzigen Gerät zusammenfassen,
- Ein Gerät erstellen, das über eine externe Stromquelle in Jeedom versorgt wird *(Zibase, IPX800 usw.)*,
- ein Gerät duplizieren, um es beispielsweise in zwei Teile aufzuteilen,
- eine Berechnung anhand mehrerer Gerätewerte durchführen,
- Mehrere Aktionen *(Makro)* ausführen.

>**WICHTIG**
>
>Man sollte virtuelle Maschinen nicht übermäßig nutzen, da sie zu einem allgemeinen Überverbrauch *(CPU/Arbeitsspeicher/Swap/Festplatte)*, längeren Latenzzeiten, einer höheren Abnutzung der SD-Karte usw. führen. Man sollte daher auf keinen Fall (alle) Geräte virtuell duplizieren, sofern dies nicht unbedingt notwendig ist! Virtuelle Maschinen sind Werkzeuge, die sparsam und nur dann eingesetzt werden sollten, wenn es wirklich notwendig ist.

# Konfiguration

## Einrichtung des Plugins

Dieses Plugin erfordert keine besondere Konfiguration und muss nach der Installation lediglich aktiviert werden.

## Jeedom-Monitor erstellen/aktualisieren

Schaltfläche zum Erstellen eines Jeedom-Internetgeräts, das Ihnen interne Informationen über Jeedom liefert:

- Für jedes Plugin mit einem Daemon gibt es einen Befehl zum Abfragen des Daemon-Status
- Für jedes Plugin, das über einen Daemon verfügt, gibt es einen Befehl zum Starten des Daemons
- Für jedes Plugin mit einem Daemon gibt es einen Befehl zum Beenden des Daemons
- Anzahl der verfügbaren Updates
- Anzahl der Nachrichten im Nachrichtencenter
- Jeedom-Version
- ein Backup erstellen
- Das Update für Jeedom (und die Plugins) starten


## Konfiguration der Geräte

Die virtuellen Geräte sind über das Menü **Plugins → Programmierung → Virtuell** zugänglich.

Klicken Sie auf ein virtuelles Gerät, um dessen Konfigurationsseite aufzurufen:

- **Name des virtuellen Geräts**: Name Ihres virtuellen Geräts.
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
- **Kategorie**: Die Kategorien des Geräts *(es kann mehreren Kategorien angehören)*,
- **Aktivieren**: Damit wird das Gerät aktiviert,
- **Sichtbar**: Damit wird das Gerät auf dem Dashboard angezeigt.
- **Automatische Aktualisierung**: Aktualisierungshäufigkeit der Info-Befehle *(per Cron – ein Assistent ist verfügbar, wenn Sie auf das Fragezeichen am Zeilenende klicken)*.
- **Rückgabe-URL**: Der Wert einer virtuellen Information kann über die API geändert werden (``http://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_VIRTUEL#&plugin=virtual&type=event&id=#CMD_ID#&value=#VALUE#``)
- **Beschreibung der virtuellen Maschine**: Hier können Sie die virtuelle Maschine beschreiben.

>**TIPP**
>
>Was die **Rückgabe-URL** betrifft, achten Sie bitte darauf, Folgendes hinzuzufügen: ``/jeedom`` danach ``#IP_JEEDOM#`` falls erforderlich.

Oben rechts stehen Ihnen zusätzlich zu den für alle Plugins gemeinsamen Schaltflächen drei weitere Schaltflächen zur Verfügung:

- **Ausdruck**: Öffnet den Ausdruckstester, um die Einrichtung bestimmter virtueller Elemente zu erleichtern.
- **Vorlage**: Ermöglicht die schnelle Erstellung eines virtuellen Geräts durch Auswahl einer Vorlage.
- **Gerät importieren**: Ermöglicht das automatische Duplizieren eines vorhandenen Geräts als virtuelles Gerät *(um Zeit zu sparen, beispielsweise um ein Gerät in zwei Teile aufzuteilen)*.

# Steuerungen

Wenn Sie auf die Registerkarte **Befehle** klicken, wird die Liste der virtuellen Befehle angezeigt:

- **ID**: Die Identifikationsnummer der Bestellung.
- **Name**:
    - **Befehlsname**: Der Name, der auf dem Dashboard angezeigt wird.
    - **Symbol**: Gegebenenfalls das Symbol, das den Befehl darstellt.
    - **Verknüpfter Info-Befehl** *(Aktionen)*: Ermöglicht die Eingabe des mit dem Aktionsbefehl verknüpften Status-Info-Befehls.
- **Typ**: Typ und Untertyp,
- **Wert**: Ermöglicht es, den Wert des Befehls in Abhängigkeit von einem anderen Befehl, einem Schlüssel *(bei der Erstellung eines virtuellen Schalters)*, einer Berechnung usw. festzulegen.
- **Einstellungen**:
    - **Statusrückgabewert** & **Zeit bis zur Statusrückgabe** *(Infos)*: Gibt an, dass der Wert auf ``Y``, ``X minutes`` nach einer Änderung. Bei einem Bewegungsmelder beispielsweise, der nur bei Erkennung ein Signal aussendet, ist es sinnvoll, ``0`` im Wert und ``4`` Zeitverzögerung, damit der Wert des Befehls 4 Minuten nach einer Bewegungserkennung wieder auf ``0`` *(sofern seitdem keine weiteren Erkennungen stattgefunden haben)*.
    - **Zu aktualisierende Information** & **Wert der Information** *(Aktionen)*: Hiermit können Sie angeben, welche Information bei der Ausführung des Befehls aktualisiert werden soll und welchen Wert sie erhalten soll.
- **Optionen**:
  - **Anzeigen**: Ermöglicht die Anzeige des Befehls auf dem Dashboard.
  - **Protokollieren**: Ermöglicht die Protokollierung des Befehls.
  - **Umkehren**: Ermöglicht es, den Wert des Befehls umzukehren *(nur Info/Binär)*.
  - **Min/Max**: Wertebereich des Befehls *(kann leer sein – Standardwerte: Min: 0/Max: 100)*.
  - **Einheit**: Einheit des Bestellwerts *(kann leer sein)*.
  - **Werteliste**: Liste von ``valeur|texte`` durch ein ``; (point-virgule)`` *(nur Aktion/Liste)*.
- **Maßnahmen**:
    - **Erweiterte Konfiguration** *(Zahnräder)*: Ermöglicht die Anzeige der erweiterten Konfiguration der Steuerung *(Protokollierungsmethode, Widget usw.)*.
    - **Testen**: Ermöglicht das Testen des Befehls.
    - **Löschen** *(Minuszeichen)*: Damit kann der Befehl gelöscht werden.

>**INFORMATION**
>
>Jedes virtuelle Gerät verfügt über eine Schaltfläche **Aktualisieren**, mit der die Aktualisierung aller Informationsfelder erzwungen werden kann.

# Beispiele für virtuelle Systeme

## Virtueller Schalter

Um einen virtuellen Schalter zu erstellen, müssen Sie zwei virtuelle Aktionen wie folgt hinzufügen:

![virtual5](../images/virtual5.png)

Anschließend speichern Sie die Einstellungen, und Jeedom fügt automatisch den Befehl für die virtuelle Information hinzu:

![virtual6](../images/virtual6.png)

Fügen Sie in den Befehlen „action“ hinzu ``On`` und ``Off``, die Steuerung ``Etat`` (dadurch kann Jeedom die Verbindung zur Zustandssteuerung herstellen).

Um ein ansprechendes Widget zu erhalten, muss der Statusbefehl ausgeblendet werden:

![virtual7](../images/virtual7.png)

Weisen Sie den beiden Aktionsbefehlen ein Widget zu, das die Statusrückmeldung verwaltet, in diesem Beispiel das Widget „light“. Klicken Sie dazu auf das kleine Zahnrad neben dem Befehl. ``On`` und wählen Sie auf der zweiten Registerkarte ``light`` als Widget:

![virtual8](../images/virtual8.png)

Speichern Sie die Einstellungen und verfahren Sie bei der Steuerung genauso ``Off``. Und Sie erhalten ein hübsches Widget, dessen Status sich bei einem Klick ändert:

![virtual9](../images/virtual9.png)

## Virtueller Schieberegler

Um einen virtuellen Schieberegler zu erstellen, muss man eine virtuelle Aktion wie folgt hinzufügen:

![virtual12](../images/virtual12.png)

Wie bereits nach dem Speichern wird Jeedom automatisch den Befehl „info“ erstellen:

![virtual13](../images/virtual13.png)

Und wie bereits erwähnt, empfiehlt es sich, die Aktion mit dem Statusbefehl zu verknüpfen und diesen auszublenden.

## Kippschalter

So erstellen Sie einen Kippschalter (oder Druckknopf): Dazu müssen Sie eine virtuelle Aktion dieses Typs erstellen:

![virtual14](../images/virtual14.png)

Anschließend speichern Sie, damit der Statusbefehl angezeigt wird:

![virtual15](../images/virtual15.png)

Hier muss im Wert des Befehls „action“ Folgendes eingegeben werden: ``not(#[...][...][Etat]#)`` *(durch Ihren eigenen Befehl ersetzen)* und den Status mit dem Befehl „action“ verknüpfen (Achtung: Der Befehl „status“ darf diesmal nicht ausgeblendet werden). Außerdem muss der Befehl „info“ als binärer Subtyp übergeben werden.

## Mehrere Bestellungen

Eine Berechnung über mehrere Befehle hinweg durchzuführen, ist ganz einfach! Man muss lediglich einen virtuellen Befehl vom Typ ``info/Numérique`` und geben Sie Ihre Berechnungen in das Feld „Wert“ ein. Der Ausdrucksprüfer kann Ihnen bei diesem Schritt helfen, die Richtigkeit zu überprüfen. Beispielsweise, um den Durchschnitt aus zwei Temperaturen zu berechnen:

![virtual10](../images/virtual10.png)

Es gibt mehrere Punkte, die korrekt umgesetzt werden müssen:

- Wählen Sie den Untertyp entsprechend der Art der Information richtig aus (hier handelt es sich um eine Durchschnittsberechnung, also um einen numerischen Wert),
- Wenn man bei Berechnungen Klammern setzt, kann man sicher sein, dass das Ergebnis der Rechenoperation stimmt,
- Das Gerät richtig aufstellen,
- Aktivieren Sie das Kontrollkästchen, um bei Bedarf einen Verlauf zu erstellen.

Hier sehen wir uns an, wie man einen Befehl erstellt, der zwei Lampen ausschaltet. Nichts einfacher als das: Man muss lediglich einen virtuellen Befehl vom Typ ``action/Défaut`` und die beiden Befehle durch ein ``&&`` :

![virtual11](../images/virtual11.png)

Es ist unbedingt erforderlich, dass der Subtyp des Befehls mit den Subtypen der angesteuerten Befehle übereinstimmt. Alle Befehle im Feld „Wert“ müssen daher denselben Subtyp haben *(alle „Sonstiges“ oder alle „Schieberegler“ oder alle vom Typ „Farbe“ usw.)*.

## Virtuelle Statusrückmeldung

Wenn Sie ein Gerät verwenden, das keine Statusrückmeldung bietet, und dieses Gerät ausschließlich über Jeedom gesteuert wird, ist es möglich, eine virtuelle Statusrückmeldung zu erhalten. Dazu muss ein virtuelles Gerät erstellt werden, das die Aktionsbefehle (z. B. Ein & Aus) des Geräts übernimmt und über einen Info-Befehl (den Status) verfügt. Anschließend muss für jeden Aktionsbefehl die Spalte „Parameter“ ausgefüllt werden, indem der Name des Info-Befehls (Status) ausgewählt und der entsprechende Wert angegeben wird.

Man kann sich auch einen virtuellen Befehl vorstellen, der mehrere Lampen ein- und ausschaltet (durch && getrennte Aktionsbefehle) und so einen Status dieses allgemeinen Befehls liefert.
