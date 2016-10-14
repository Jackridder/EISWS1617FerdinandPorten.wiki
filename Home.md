#Expose 
##Nutzungsproblem

Oft ist es schwierig an Medikamente zu kommen (vor allem an speziellere), da es ein breites Spektrum an Arzneimitteln gibt und diese nicht überall und zu jeder Zeit verfügbar sein können. Je nach Notwendigkeit aber, ist eine sofortige Einnahme nötig, aber die Suche nach Apotheken und den Medikamenten gestaltet sich schwierig und zeitintensiv (Medikament muss erst bestellt werden, bei einem Online Dienst muss das Rezept erst eingeschickt werden, die Apotheken im näheren Umkreis sind mehrere Kilometer entfernt (ländlich Lebende)). Zudem gibt es zwar zahlreiche Möglichkeiten Medikamente zu finden oder welche zu bestellen oder Apotheken in der Nähe zu finden, aber keine kombinierte Lösung, sondern nur Einzellösungen.


##Zielsetzung

Der Nutzer soll mit Hilfe der Anwendung verschiedene Informationen über sich speichern können und Informationen über die Medikamente erfahren können. Bei den Informationen handelt es sich um: 
eine Eingrenzung des Umkreises, damit der Nutzer primär angezeigt bekommt, welche Apotheken unmittelbar im Umkreis sind
welche Allergien vorliegen, um einen genauen Zuschnitt für die richtigen Medikamente erstellen zu können
die Möglichkeit der Lieferung z.B. bei eingeschränkter Mobilität
eine langfristige Einnahme der Medikamente, damit der Nutzer diese z.B. wöchentlich in einer Apotheke abholen kann oder geliefert bekommt
welcher Zyklus ist bei der Einnahme gefordert (z.B. 3 Mal täglich)

Zusätzlich soll dem Nutzer bei einmaligen Nutzungen angezeigt werden, wo das ausgewählte Medikament aktuell vorrätig ist. Außerdem kann der Nutzer durch ein Bewertungssystem feststellen, wie erfolgreich das Medikament wirkt. 

##Verteilte Anwendungslogik

Fordert der Nutzer eine Verfügbarkeitsliste mit Apotheken in der Nähe, die das Medikament vorrätig haben an, wird ihm diese Liste durch den Server erstellt und dann auf dem Endgerät dargestellt. Außerdem wird je nach Zuverlässigkeit des Nutzers das Medikament aus der Verfügbarkeitsliste genommen bevor der Nutzer das Medikament abgeholt oder geliefert bekommt. Der Server ist für die Datenhaltung und die Speicherung der vom Nutzer gegebenen Daten zuständig. Gibt der Nutzer z.B. eine Allergie an, so werden ihm nur Medikamente vom Server vermittelt, die keine Inhaltsstoffe enthalten, gegen die der Nutzer allergisch ist.
Der Client übermittelt die wichtigsten Daten an den Server und sendet an diesen ebenfalls Anfragen, falls der Nutzer Informationen anfordert. Diese Verfahren gewährleisten die verteilte Logik.



##Wirtschaftliche und gesellschaftliche Aspekte

Diese Anwendung soll allen Menschen helfen, die nach bestimmten Medikamenten suchen. Dabei soll die App zum Beispiel verhindern, dass ein Kunde eine Apotheke auf Verdacht ansteuert, obwohl diese das gewünschte Medikament nicht verkauft. So müsste dieser im Folgeschluss weitere Apotheken auffinden, bis er das gewünschte Medikament kaufen kann. Die Anwendung soll im Vorfeld aufklären an welchen Orten Arzneimittel aufzufinden sind. Im Idealfall kann dieses online bestellt und zum Wohnort ausgeliefert werden.

#Erste Recherche: 

Betäubungsmittelgesetz „Regelung“: — Dritte dürfen Medikamente abholen (damit wahrscheinlich 					     auch Apotheker)
					— 8 Tage sind die Rezepte gültig
					— Anderes Rezept (muss berücksichtigt werden beim 						     Einscannen)
					— Folgebezug ist möglich (regelmäßige Lieferung)
					— Rezepte die nicht eingelöst werden müssen zurückgesendet 					     werden
					— (Eventuell eine Vollmacht für die Apotheke oder den 						     Apotheker ausstellen lassen)

Google Maps API: 	— Nur zur Suche nach Apotheken (nicht nach Medikamenten in der Nähe)
		       	— Medikamentensuche über interne Schnittstelle mit Aufruf an Datenbank
			— Umkreissuche
			— Notfallapotheken ebenfalls anzeigen (außer wenn andere in der Nähe 				     geöffnet sind, ansonsten per Optionen einschalten)

Anwendungsfunktionen:	— Suchen (nach Medikamenten, Symptomen, Krankheiten…)
				— Nächste Apotheken (mit Notfallapotheken und Öffnungszeiten)
				— Forum mit Hinweis: Nur Ratschläge/Informationen
				— Profil mit auto. Bestellung(en) und Reminder
				— Bestellen bzw. liefern lassen
				— Rezeptpflichtige Medikamente bestellen/reservieren (als 					     Versicherung reicht ein Foto des Medikamentes mit den 						     angegebenen Daten)
				— Verweise von Medikamenten zu Foreneinträgen die „zertifiziert“ 				     sind (z.B. steht beim Medikament: BtM. Klickt man darauf wird 				     man auf das Forum verwiesen mit der entsprechenden Erläuterung 				     zum BtM)
				— Medikament reservieren für XX Stunden
				— Wo sind welche Medikamente verfügbar?
				— Öffnungszeiten können per Hand eingetragen werden (falls welche 				     Fehlen)

Recherche:	— Apothekenfinder
			— Zeigt Apotheken in der Nähe an
			— Keine Öffnungszeiten (laut Kommentaren)
			— Notdienste (aber immer)
			— Routenfunktion
			— Ermöglicht Suche nach Apotheken

		— ApothekenApp
			— Zeigt Apotheken in der Nähe an
			— Zeigt oft Öffnungszeiten an
			— Notdienste
			— Medikamentenreservierung (mit Rezept oder ohne)
			— Medikamentensuchen
			— Rezept fotografieren
			— Für uns: Kein Beipackzettel, keine Preise, Öffnungszeiten nicht überall



		— shop-apotheke.com
			— Online Medikamente bestellen
			— Rezept per Post einsenden
			— Lieferstatus (verfügbar, nicht verfügbar)

	Foren:

		— onmeda.de
			— Forum zur Diskussion
			— Expertenvorschläge
			— Informationen zu Medikamenten
			— Informationen zu Krankheiten/Symptomen
			— Informationen zu Schwangerschaften
			— Gesund leben
			— Magazine
			— Selbsttest

		— paradise.de
			— Fragen stellen
			— Beantwortet, nicht ausreichend beantwortet und nicht beantwortet
			— Vorschläge + Interessanteste Themen
			— Offene Fragen (jeder kann diese beantworten)

Disclaimer: Das Informationsangebot dient ausschließlich Ihrer Information und ersetzt in keinem Fall eine persönliche Beratung, Untersuchung oder Diagnose. 
Die bereitgestellten Inhalte können und dürfen nicht zur Erstellung eigenständiger Diagnosen und/oder einer Eigenmedikation verwendet werden. (Bitte beachten Sie dazu den Haftungsausschluss)



##Notiz: 
Medikament ausgegeben und gleichzeitig reserviert.
Bei modernen Apotheken: Im System wird das Medikament vom Apotheker reserviert sobald er es einträgt und das wird dem Anwender der App angezeigt als “nicht mehr verfügbar”.
Bei alten: First Come First Serve (wird online sofort bezahlt, ist der Artikel nicht mehr verfügbar, wird nur reserviert bekommt der Kunde das Produkt)
Präsenzbestand (eventuell)
