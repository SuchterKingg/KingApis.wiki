# GUIAAPI
Die GUIApi vereinfacht das erstellen von einfachen GUIs für die Spieler nutzung 
oder auch für andere Zwecke.

## GUI Erstellen:
``` 
   GuiBuilder gui = new GuiBuilder(27, "Test");
```

Bei dem erstellen der GUI wird als erstes nach einer Größe gefragt (3*9 = 27).
Das zweite Argument ist der Name der GUI der oben rechts angezeigt wird.

## Items hinzufügen:
```
   GuiBuilder gui = new GuiBuilder(27, "Test");

   gui.setItem(0, new ItemBuilder(Material.ACACIA_BOAT).build());
```

Die setItem funktion ist so aufgebaut, dass man als erstes den Slot des Items angibt
und dann das Item an sich (In diesem Fall habe ich den Itembuilder genutzt der auch in dieser Api mit inbegriffen ist.
Itemstacks sind auch möglich).

## 
