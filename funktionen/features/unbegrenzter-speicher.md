---
description: Das (fast) unendliche Lager auf GrieferGames
---

# 📦 Unbegrenzter Speicher

Auf dem Cloud-Netzwerk wurden **Unbegrenzte Speicher** eingeführt, um eine Alternative zu den Komprimierungsmöglichkeiten des 1.8-Netzwerks zu bieten.

![](<../../.gitbook/assets/0 (1) (1).png>)

## Funktion

In einem unbegrenzten Speicher können bis zu **2.147.483.647 Einheiten** eines Items gelagert werden. Dabei kann pro Speicher nur **ein vorher festgelegtes Item** (siehe [Herstellung](unbegrenzter-speicher.md#herstellung)) gelagert werden.

Die Verwendung mit Trichtern ist ganz normal möglich. Dabei werden die ersten 26 Slots normal befüllt, der letzte Slot bleibt frei. Items, die dort abgelegt werden, wandern in das zusätzliche Lager.

Die gelagerte Menge wird im Titel unter „Storage:“ angezeigt. Sie aktualisiert sich erst, wenn das Lager erneut geöffnet wird. Ab 10.000 Items wird die Menge in Tausend abgerundet dargestellt (z. B. „12k“), ab 10 Millionen Items in Millionen (z. B. „15m“).

Items aus dem zusätzlichen Lager können per Trichter entnommen werden. Außerdem rutschen sie in die sichtbaren Slots nach, sobald du Items per Shift-Klick aus dem Lager nimmst oder das Lager aktualisierst, indem du ein Item aus deiner Hand hineinlegst.

<figure><img src="../../.gitbook/assets/image (26) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
<mark style="color:orange;">**Achtung:**</mark> Der unbegrenzte Speicher verhält sich zunächst wie ein normales Fass. So können grundsätzlich auch Items in die sichtbaren Slots gelegt werden, für die der zusätzliche Speicher nicht vorgesehen ist. Befindet sich auf einem der Slots ein nicht kompatibles Item, steht die Funktion des zusätzlichen Speichers nicht zur Verfügung.
{% endhint %}

{% hint style="danger" %}
<mark style="color:red;">**Warnung:**</mark> Werden Items mit zusätzlichen Eigenschaften (Signierungen, Verzauberungen o. Ä.) in den zusätzlichen Speicher gelegt, verlieren diese ihre Eigenschaften.
{% endhint %}

## Herstellung

Das Rezept zur Herstellung eines unbegrenzten Speichers benötigt 4 Truhen, 2 Netheritbarren, 1 Enderauge, 1 Fass und das zu lagernde Item.

<figure><img src="../../.gitbook/assets/image (37) (1).png" alt=""><figcaption><p>Herstellungsrezept</p></figcaption></figure>

{% hint style="info" %}
Der Gegenstand oben in der Mitte bestimmt den zu lagernden Gegenstand.
{% endhint %}

{% hint style="success" %}
Für neue Items aus einer neuen Minecraft-Version (z. B. aus 26.2) stehen automatisch unbegrenzte Speicher zur Verfügung.
{% endhint %}

## Aussehen

Unbegrenzte Speicher werden als Fässer dargestellt.

{% hint style="info" %}
Bis zum Versionsupgrade auf Minecraft 26.2 konnten unbegrenzte Speicher auch aus Kisten der [CustomBlocks](../../allgemein/clients-and-modifikationen/customblocks.md) hergestellt werden. Die Mod wurde mit dem Upgrade entfernt, neue Speicher entstehen nur noch aus Fässern.
{% endhint %}

## Anzeige am Speicher

Mit dem Item **Unendliches Lager - Display-Aktivierung** lässt du vor einem unbegrenzten Speicher anzeigen, welches Item darin lagert und wie viel davon. Halte das Item dazu in der Hand und klicke damit auf den Speicher.

Mit **Sneaken + Rechtsklick** auf den Speicher kannst du die Anzeigeoption später bearbeiten.

{% hint style="info" %}
Jeder unbegrenzte Speicher kann nur eine Anzeige haben. Die angezeigte Menge wird nicht bei jeder Änderung sofort aktualisiert.
{% endhint %}

### Ausnahmen

Folgende Items stehen nicht zur Verfügung: Leuchtfeuer, Spawner, Spawn-Eier, Shulker-Kisten und Shulker-Schalen, Bündel, Drachenei, Elytren, Knospender Amethyst, Verstärkter Tiefenschiefer, befallene Blöcke und Fässer.

Außerdem kann für Items, die zusätzliche Informationen benötigen (wie z. B. Tränke, getränkte Pfeile, Verzauberungsbücher, beschriebene Bücher, Karten, Ziegenhörner, Seltsame Suppe oder Eimer mit Axolotl bzw. Tropenfisch), kein unbegrenzter Speicher erstellt werden.

## Abbau

Unbegrenzte Speicher können nur abgebaut oder zerstört werden, wenn keine Items mehr im zusätzlichen Speicher liegen. Andernfalls erscheint eine Warnung im Chat.

![](../../.gitbook/assets/5.png)

## Unbegrenzter Bücherspeicher

Der **unbegrenzte Bücherspeicher** lagert verzauberte Bücher. Er wird als gemeißeltes Bücherregal dargestellt und entsteht aus einem eigenen Rezept: 4 Truhen, 2 Netheritbarren, 1 Enderauge, 1 gemeißeltes Bücherregal und 1 verzaubertes Buch (oben in der Mitte).

Jedes eingelagerte Buch wird in Stufe-1-Bücher umgerechnet. Eine höhere Stufe kostet doppelt so viele Stufe-1-Bücher wie die Stufe darunter: Stufe 2 kostet **2**, Stufe 3 kostet **4**, Stufe 4 kostet **8**. So kannst du Bücher in jeder Stufe wieder entnehmen, solange genug Stufe-1-Bücher vorhanden sind.

Ein Buch mit mehreren Verzauberungen wird dabei aufgeteilt. Jede Verzauberung landet einzeln im Speicher.

{% hint style="warning" %}
Umbenannte Bücher, Bücher mit Fluch und weitere Verzauberungen auf demselben Buch sowie Bücher über der Maximalstufe der Verzauberung werden nicht eingelagert.
{% endhint %}

### Einlagern

1. Halte ein verzaubertes Buch in der Hand.
2. Rechtsklicke damit auf einen Platz des Bücherregals.

Trichtern ist das Einlagern ebenfalls möglich. Es werden nur gültige verzauberte Bücher angenommen.

### Entnehmen

1. Klicke mit leerer Hand auf einen freien Platz des Regals. Alternativ schleichst du und klickst mit leeren Händen.
2. Im Menü „Bücherspeicher“ siehst du je Verzauberung die Gesamtmenge als Stufe 1 und, wie viele Bücher höherer Stufen daraus werden.
3. Klicke eine Verzauberung an und wähle im Menü „Entnehmen“ die gewünschte Stufe.

Das Menü bleibt offen, damit du mehrere Bücher hintereinander entnehmen kannst. Ist das Inventar voll oder reichen die Bücher nicht, erscheint eine Meldung im Chat.

### Bücher im Regal

Über „Bücher im Regal“ legst du für die **ersten drei Plätze** fest, welches Buch dort stehen soll. Du wählst Verzauberung und Stufe. Liegt genug im Speicher, füllt sich der Platz von selbst nach, sobald das Buch entnommen wurde. So können auch Trichter die festgelegten Bücher abziehen.

Linksklick ändert die Belegung, Rechtsklick entfernt sie.

{% hint style="info" %}
Die drei festgelegten Bücher zählen zum Speicher. Sie werden beim Entnehmen über das Menü mitverbraucht, wenn die restliche Menge nicht reicht.
{% endhint %}

### Abbau

Der Bücherspeicher kann nur abgebaut werden, wenn keine Bücher mehr darin liegen. Solange etwas eingelagert ist, lässt er sich auch nicht durch Explosionen, Feuer oder den Wither zerstören.

## Unbegrenzter Trankspeicher

Der **unbegrenzte Trankspeicher** lagert Tränke. Er wird als Braustand dargestellt und entsteht aus einem eigenen Rezept: 4 Truhen, 2 Netheritbarren, 1 Enderauge, 1 Braustand und 1 Trank (oben in der Mitte).

Jede Sorte wird einzeln gezählt. Trinkbare Tränke, Wurftränke und Verweiltränke sind eigene Sorten, ebenso die normale, die verlängerte und die verstärkte Variante. Du kannst jede Sorte einzeln wieder entnehmen.

In einem Trankspeicher wird nicht gebraut. Zutat und Blaze-Pulver werden wie ein Trank eingelagert, sobald du sie hineinlegst.

{% hint style="warning" %}
Umbenannte Tränke, Tränke mit eigener Farbe, eigenem Namen oder zusätzlichen Effekten sowie alle anderen Gegenstände werden nicht eingelagert. Getränkte Pfeile gehören nicht dazu.
{% endhint %}

### Einlagern

1. Halte einen Trank in der Hand.
2. Rechtsklicke damit auf den Braustand.

Trichtern ist das Einlagern ebenfalls möglich. Es werden nur gültige Tränke angenommen.

### Entnehmen

1. Rechtsklicke mit leerer Hand auf den Braustand.
2. Im Menü „Trankspeicher“ siehst du je Trank die Gesamtmenge und die Menge je Sorte.
3. Klicke einen Trank an und wähle im Menü „Entnehmen“ die gewünschte Sorte.

Das Menü bleibt offen, damit du mehrere Tränke hintereinander entnehmen kannst. Ist das Inventar voll oder ist der Trank nicht im Speicher, erscheint eine Meldung im Chat.

### Tränke im Braustand

Über „Tränke im Braustand“ legst du für die **drei Plätze** fest, welcher Trank dort stehen soll. Du wählst Trank und Sorte. Liegt genug im Speicher, füllt sich der Platz von selbst nach, sobald der Trank entnommen wurde. So können auch Trichter die festgelegten Tränke abziehen.

Linksklick ändert die Belegung, Rechtsklick entfernt sie.

{% hint style="info" %}
Die drei festgelegten Tränke zählen zum Speicher. Sie werden beim Entnehmen über das Menü mitverbraucht, wenn die restliche Menge nicht reicht.
{% endhint %}

### Abbau

Der Trankspeicher kann nur abgebaut werden, wenn keine Tränke mehr darin liegen. Solange etwas eingelagert ist, lässt er sich auch nicht durch Explosionen oder den Wither zerstören.

## Mögliche Fehlerquellen

### Item-gebundener unbegrenzter Speicher

Ist ein unbegrenzter Speicher platziert, ist nicht mehr ersichtlich, für welches Item er hergestellt wurde. Das lässt sich durch Abbauen herausfinden. Liegen Items im zusätzlichen Speicher, kann davon ausgegangen werden, dass der unbegrenzte Speicher für das Item hergestellt wurde, welches sich in den sichtbaren Slots des Speichers befindet.

### Spielsteine

Spielsteine werden von Trichterfiltern und Ähnlichem als das ursprüngliche Item erkannt. Sie werden aber in den letzten Slot des unbegrenzten Speichers und nicht in den zusätzlichen Speicher eingelagert und blockieren so die weitere Funktion.

### Verzauberte Items

Das Einlagern verzauberter Items per Trichter wird blockiert. Das kann ggf. dazu führen, dass der Trichter-Slot blockiert wird.

### Beschädigte Items

Beschädigte Werkzeuge, Waffen oder Rüstungsteile werden nicht in den zusätzlichen Speicher übernommen.

### Freigabe-Flags („use“)

Die Freigabe-Flag für normale Fässer (`use barrel`) wirkt auch für die unbegrenzten Speicher.
