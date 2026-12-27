# 💎 Showcase, Truhen & Vitrinen

Vitrinen und Showcases ermöglichen es dir, Items sicher und dekorativ auf deinem Plot darzustellen – perfekt für Shops, Sammlungen oder besondere Items.

## Showcase-Truhen

Die Showcase-Truhe ist ein Behältnis, das von anderen Spielern geöffnet werden kann, in das sie aber weder Items hineinlegen noch daraus entnehmen können. Wie in den Abbildungen zu sehen, wird dafür eine Truhe im Amboss in „Showcase“ umbenannt.

<div><figure><img src="../../.gitbook/assets/unknown (14).png" alt="" width="237"><figcaption><p>Truhe vor dem Umbenennen</p></figcaption></figure> <figure><img src="../../.gitbook/assets/unknown (22).png" alt="" width="315"><figcaption><p>Umbenennen in „Showcase“ im Amboss</p></figcaption></figure></div>

Showcase-Truhen können zwar durch Freigabe des entsprechenden Materials oder durch Vertrauen des Spielers von anderen Spielern geöffnet werden, jedoch kann nur der Grundstücksbesitzer Items hineinlegen oder entnehmen.

Damit andere Spieler den Inhalt der Kiste einsehen, aber nicht ändern können, muss die Use-Flag für den entsprechenden Behälter gesetzt werden. Das geschieht mit dem Befehl `/p flag set use <Item-Name>`. Für Redstone-Truhen lautet der Befehl also `/p flag set use trapped_chest`. ACHTUNG: Je nach ID gebt ihr damit ALLE Kisten frei.

{% hint style="warning" %}
Die Flag gilt für **alle Behälter dieses Typs auf dem Grundstück**, nicht nur für den Showcase.

Wird beispielsweise eine **Redstone-Truhe** mit der Flag `trapped_chest` als Showcase verwendet, können Spieler auch auf andere Redstone-Truhen zugreifen.

Daher sollte man diesen Behältertyp **nicht für das eigene Lager verwenden**.
{% endhint %}

## Vitrinen

Mit einer **Vitrine** können Items auf dem Grundstück ausgestellt werden. Das Item wird dabei lediglich **angezeigt bzw. gespiegelt** und nicht aus dem Inventar entfernt.

Die Vitrine ist unter anderem im **Amin-Shop** im Tausch gegen **Adventure-Coins** erhältlich.

<figure><img src="../../.gitbook/assets/QMaElxj.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Eine **Vitrine** kann mit einer Spitzhacke mit **Behutsamkeit** abgebaut werden. Dabei bleibt die Vitrine als Item erhalten und kann anschließend erneut platziert werden.
{% endhint %}

Einrichten können die Vitrine nur der Grundstücksbesitzer und vertraute Spieler. Alle anderen Spieler öffnen mit einem Rechtsklick eine Ansicht des ausgestellten Items und sehen dort alle Details, z. B. Verzauberungen und Beschreibung.
