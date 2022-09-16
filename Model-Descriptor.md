## Background

Im alten Framework waren die Definition des Datenmodells und die Umsetzung mit MySQL fest miteinander verschmolzen. Einzelne Felder eines Modells waren Objekte, die für jedes Feld in jedem Modell-Objekt instantiiert wurden. Das waren mehrere hundert Objekte für ein durchschnittliches Dokument im Speicher. 

Durch die Feld-Objekte ist das Datenmodell selbst-beschreibend. Es kann über die Felder eines Objekts iteriert werden. Das wurde in der Vergangenheit für einen Form-Builder und auch für die Erzeugung von XML verwendet. Der Form-Builder wird nicht mehr eingesetzt, aber es gibt immer noch viele Use Cases für die Modellbeschreibung. 

## Anforderungen der neuen Implementation

1. Die Objekte für die Beschreibung des Datenmodells sollen nur noch einmal existieren. Das spart Speicher und Zeit. Vielleicht 
   wird der Unterschied sogar messbar sein, beim Indexieren oder Import einer größeren Zahl von Dokumenten.
  
   Dadurch, dass die Beschreibung aus den eigentlichen Modellklassen ausgelagert wird, werden diese auch einfacher. Im ersten 
   Schritt wird sich die API aber kaum ändern. 

2. Die neue Beschreibung soll dezentral erweiterbar sein. Damit können in der Application oder in einer Implementation des 
   Datenmodells für einen bestimmtes Datenbanksystem, weitere Informationen zu Modellen und Feldern hinzugefügt werden.

   In der Application könnten z.B. Informationen zur Gruppierung und Anzeige im Metadaten-Formular hinzugefügt werden, die dann 
   über die Descriptor-Objekte abrufbar sind.

3. Es soll auch möglich sein neue Modellklassen hinzuzufügen. Auf diese Weise könnte das Datenmodell in einem Paket erweitert 
   werden. 

4. Es soll eine Unterscheidung zwischen "HARD" und "SOFT" Feldern geben. Die harten, fest implementierten Felder, sind in der 
   Datenbank durch Tabellen und Spalten modelliert. Die soften, lokal definierten Felder, wie auch Enrichments, sollen über 
   allgemeine Mechanismen gespeichert werden. 

5. Die lokalen (soften) Felder sollen nicht über PHP-Magic Methods wie fest implementierte Felder über GET/SET-Funktionen mit dem 
   Namen des Felds verfügbar sein. 

   Dynamische GET/SET-Funktionen für konfigurierte Felder können zu Konflikten mit existierenden Funktionen führen. Die Funktionen 
   für die festen Felder können in einem Interface definiert werden. Wenn einfache Funktionen für ein lokales Feld wichtig sein 
   sollten, dann wäre es immer noch Möglich diese Funktionalität nachträglich zu ergänzen.

6. Lokal definierte Felder müssen im XML auftauchen. Im Prinzip könnten wir es bei Enrichments belassen, diese aber auf das 
   gesamte Datenmodell ausweiten und auch komplexe Typen, die wiederum Felder haben zulassen.

7. In die Formulare könnten lokale Felder automatisch auf eine Standard Art und Weise aufgenommen werden, z.B. am Ende des 
   Formulars mit einem dem Typ entsprechenden Formular-Element. Diese Standard-Integration könnte durch die Konfiguration der 
   Felder und Modelle im Datenmodell angepasst werden.

TODO Design ausbauen und Umsetzung dokumentieren