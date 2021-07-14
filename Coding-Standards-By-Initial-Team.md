During our project we followed the XP Practice "Coding Standards" to uniform our code and follow good practices.
Even though we can not force you to follow them, we still recommend you to keep them in mind to enforce consistency throughout the entire code. Trust us, this will make your life easier in the long run 🐧

1. Methodenaufbau: <br>
Erste Zeile: Methodennamen mit Parameter<br>
-> Dabei immer Präfix _[a | an]_ für Parameter wie zB. `aString`, `anObject`<br>
2 - n.Zeile : Kommentar<br>
n+1. Zeile: Zeile leerlassen<br>
n+2. Zeile: lokale Variablen<br>
n+3. Zeile: Methodencode <br>

2. Wenn es `basicAccessor` und `accessor` gibt, muss `accessor` kommentiert werden.

3. Letzte Zeile einer Funktion mit keinem Punkt.


4. In Kommentaren: Klassen werden großgeschrieben.


5. Konstruktor auf Klassenseite setzt nur die Parameter, welche übergeben werden.


6. Initialize der Variablen stets in der `initialize`-Methode der Klasse (möglichst lazy init vermeiden).


7. Hardgecodede Daten als Konstanten auf Klassenseite / Klassenmethoden


8. Konstruktoren nicht mit `with:with:with:...` sondern `havingString: readingFromFile:` etc

9. Konstruktoren stets mit Präfix `new`


10. Bei Cascades folgender Aufbau (Methoden in extra Zeilen und eins eingerückt):<br>
	`objekt`<br>
		&ensp;&ensp;&ensp;`methode1;`<br>
		&ensp;&ensp;&ensp;`methode2`<br>


11. Bei Blöcken keine Leerzeichen zwischen Blockinhalt und Blockklammern.

12. Format bei Ein-Statement-Blöcken, sofern Codezeile nicht zu lang: <br>
	`someCode: [statement]`<br>
    Format bei Blöcken mit mehreren Statements:<br>
	`someCode: [`<br>
		&ensp;&ensp;`statement1.`<br>
		&ensp;&ensp;`...statementN]`<br>
 

13. In Schleifen haben Variablen auch die Vorsilbe _[a | an]_ (wie in Parametern) <br>
	Bsp: `self submorphs do: [:aMorph | ...]` <br>
	und nicht `self submorphs do: [:morph | ...]` <br>
Ausnahme bilden Variablen, die keine Collection von Objekten sind, hier wird _the_ verwendet <br>
	Bsp: `self doSomethingSelector ifNotNil: [:theSymbol | ...]` <br>


14. Klammern bei Code über mehrere Zeilen wie folgt: (Smalltalk-style brackets) <br>
	`self submorphs do: [:aMorph |`<br>
	&ensp;&ensp;&ensp;&ensp;`code]`


15. `has<>`, `is<>`-Methoden, die nicht direkt den Wert einer Instanzvariable wiedergeben in Category “testing”.


16. Leerzeile zwischen super und eigentlichem Code:<br>
	`super initialize.`<br><br>
	`code ...` <br>

17. Leerzeile vorm Return


18. Leerzeichen bei Punkten: `10 @ 10`

