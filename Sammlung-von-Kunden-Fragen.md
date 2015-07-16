# Kalender & Kalender-Abos
## wo liegt der Unterschied zwischen den einzelnen Mitgliedern zugeordneten Kalendern und Kalender-Abos?
Das Kalender-System ist vergleichbar zu dem von Outlook. Jede Person hat einen Kalender. Zusätzlich hat jeder Raum, der verwaltet wird, einen Kalender, den mehrere Benutzer abonnieren können. Standardmäßig spielen die Kalender der einzelnen Personen eine untergeordnete Rolle für Sie. Wichtiger ist, welche Abonnements ein Benutzer hat. Auf den Verein übertragen: 
- Jedes Team hat einen Team-Kalender. Jedes Teammitglied kann diesen Kalender einsehen (= abonnieren).
- Das Abonnieren eines Team-Kalenders funktioniert automatisch, sobald man dem Team zugeteilt wurde.
- Zusätzlich hat jede Person, einen eigenen Kalender. Auch diesen Kalender könnte theoretisch jemand anderes abonnieren (dies passiert aber nicht automatisch).

## Ich habe nun vor für jede Übungsgruppe ein Team zu bilden und diesem Team dann auch einen Kalender
(-Abo) zuzuordnen.  Z.B. Team Rosdorf, Kalender Rosdorf. Wie gehe ich vor?
Wenn Sie ein neues Team erstellen, dann wird automatisch ein Team-Kalender miterstellt, der mit diesem Team verbunden ist. Die Kalender-Abos (=Verbindung zwischen einem Benutzer und dem Kalender) werden automatisch erstellt, wenn Sie jemandem als Spieler diesem Team zuweisen. Nur wenn jemand nicht Spieler des Teams ist und dennoch den Kalender sehen soll, erzeugen Sie manuell ein Kalender-Abo. 

## Gibt es nun  eine Listfunktion, in der ich sehen kann, welches Mitglied welchem Team zugeordnet ist bzw. welchem Kalender - (Abo)
Eine Übersicht, welche Personen einen Kalender abonnieren, erhalten Sie wie folgt (verdeutlicht durch beigefügten Screenshot):
-	Navigation zum Team-Modul
-	Öffnen eines konkreten Teams
-	Öffnen des Reiters „Kalender“
-	Doppelklick auf den eingetragenen Kalender
-	Im Fenster, das sich neu öffnet, auf den Reiter „Kalender-Abos“ navigieren.


# Löschen & Wiederherstellen
## Kann ich Einträge aus goalio entfernen?
## Teams, die ich bereits angelegt hatte, wurden entfernt. Wie kann dies passieren?
## Woran sehe ich, was alles mitgelöscht wird?
## Wann sollte ich Informationen löschen und wann reicht ein Austrittsdatum?
## Was muss ich bzgl. Datenschutz beachten, wenn ich Mitgliederinformationen nicht löschen möchte?

# Mitglieder anlegen u.ä.
## wie lege ich folgenden Praxisfall an?
 - Mitglied seit 01.10.2014 (Tobias Nowottnick)
- will ab 1.10.14 vierteljährlich zahlen (15 Euro)
- bisher habe ich nichts eingezogen und wurde auch noch nichts gezahlt, weder f. 2014
noch in 2015

# Beiträge und ähnliches
## Wie kann der Saldo in der Mitgliederliste auf 0€ gesetzt werden? Warum passt er sich nicht an?
- Caching des derived fields, das jede Stunde aktualisiert wird. Dadurch kann der Saldo verzögert aktualisiert werden.

## Ein Mitglied das bisher auf jährliche Zahlweise stand und jetzt auf monatlich umgestellt werden soll. Es wurde bereits im Beitragskonto abgerechnet. -> Wie führe ich die Korrektur durch, damit es jetzt nur für ein halbes Jahr abgerechnet wird?

## Beitragseinzug/ Zahlungslauf
### Was bewirken die Optionen, die ich beim Anlegen eines Zahlungslauf konfigurieren kann? In welcher Reihenfolge werden sie beachtet?
- Entscheidungsdiagramm aufzeichnen.
- Was ist das technische Kriterium, das beispielsweise hinter "Altschulden" liegt?

- Frage von Nicole Welcer am 14.07.2015, weshalb im Zahlungslauf ohne Altschulden nicht alle grau markierten Beitragskonto-Einträge abgerechnet werden:
die Antwort ist, dass die anderen beiden Einträge keine „MemberFee“ sondern Disbursement und Dunning sind. Wenn Altschulden nicht mit abgerechnet werden, dann werden nur offene „Beiträge“ also AccountingMemberFee Einträge geladen. Und die Bankgebühr ist als solche angelegt, die anderen beiden nicht.
die unterschiedliche Abrechnung der Mitglieder ist darauf zurückzuführen, dass Anfang des Jahres die Lastschrift-Rückbuchungen über manuelle Einträge erzeugt wurden und noch nicht über den Mechanismus, der über die Status-Änderung getriggert wird. Bei Lisa-M. Roch war der Eintrag vom 28.02.2015. Über diese Sache hatten wir vor einigen Wochen bereits ausführlich gesprochen.
Im Effekt wurde die (im Screenshot markierte) Beitragsbuchung (8,00€) nicht dem vergangenen Zahlungslauf zugeordnet, sondern als nicht-abgerechnete Forderung markiert.
Die anderen beiden Einträge (Lastschriftrückgabe: 24€ und Mahngebühr 3€) werden vom Zahlungslauf nur dann abgerechnet, wenn „Altschulden mitabrechnen“  angehakt ist. Wenn dieser Haken nicht gesetzt ist, werden nur die entsprechenden „Mitgliedsbeitrags-Buchungen“ (d.h. die Objektart inkl. folgender vier Status-Vergaben) abgerechnet:
Die drei anderen Objektarten (Einzahlung, Auszahlung und Mahnung) werden nur abgerechnet wenn „Altschulden“ mitabgerechnet werden.


## Einnahmen-Diagramm
 Einen Aspekt sollten Sie in jedem Fall auch regeln und dem Nutzer erklären können: Was passiert mit den Bankgebühren (Rücklastgebühren) und den beim Mahnlauf gebuchten „Bearbeitungsgebühren“. Werden diese ebenfalls anteilig auf die Beitragsarten bzw. auf jede Abteilung aufgeteilt? Dieses wäre nur konsequent.