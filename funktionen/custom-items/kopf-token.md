---
description: Mit einem Kopf-Token trotz Wartezeit einen Spielerkopf holen
---

# Kopf-Token

Mit einem **Kopf-Token** holst du dir über `/kopf` den Kopf eines Spielers, auch wenn deine Wartezeit noch läuft. Pro Kopf wird **ein** Token verbraucht.

Die Tokens liegen auf deinem Account. Deine normale Wartezeit läuft dabei weiter und wird durch den Token nicht zurückgesetzt.

## So funktioniert der Token

1. Du brauchst mindestens **einen** Kopf-Token.
2. Nutze `/kopf <Name>` mit dem Minecraft-Namen des Spielers.
3. Der Kopf landet in deinem Inventar. Dafür wird **ein** Token abgezogen.

Ist deine Wartezeit schon abgelaufen, wird kein Token verbraucht. Dann gilt die Wartezeit deines Rangs.

{% hint style="info" %}
Den Befehl `/kopf` gibt es ab dem [Titan-Rang](../grundbefehle/range/titan-rang.md). Die Wartezeit ohne Token steht dort und beim [Griefer-Rang](../grundbefehle/range/griefer-rang.md).
{% endhint %}

{% hint style="warning" %}
`/randomkopf` nimmt keine Kopf-Tokens an. Den Befehl kannst du nur nutzen, wenn deine Wartezeit abgelaufen ist.
{% endhint %}

{% hint style="warning" %}
Dein Inventar braucht einen freien Platz. Ist es voll, bekommst du keinen Kopf und es wird kein Token verbraucht.
{% endhint %}
