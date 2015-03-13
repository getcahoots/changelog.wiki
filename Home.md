# Changelog

## Release 1.0.0 (12. März 2015)

### Extension

  * Verbesserte Firefox-Kompatibilität: Die Extension durchläuft derzeit den Reviewprozess von Mozilla, ist aber bereits über diesen direkten [Link](https://addons.mozilla.org/de/firefox/addon/cahoots/versions/?page=1#version-1.0.0) installierbar.
  * Optimierungen am User Interface: Neben einer Optimierung der Kennzeichnung verifizierter Quellen wird nun zusätzlich die Funktion (Rolle) der Person in der jeweiligen Organisation visualisiert.
  * API-Anbindung: Die Daten innerhalb der Extension werden nun nicht mehr lokal gespeichert, sondern über eine eigens entwickelte RESTful API (siehe OpenAPI) abgerufen. Um Eure Bandbreite zu schonen werden die Daten lokal gecacht und einmal am Tag mit der API synchronisiert.

### Website

  * Layout / Design: Wir haben die Website vollständig neu entworfen. Neben dem neuen Design findest du nun auch weitere Informationen zu den Zielen des Projektes und erfÃ¤hrst, wer hinter Cahoots _steckt_.
  * Integration der Extension: Noch nicht sicher, ob Du Cahoots installieren möchtest? Kein Problem. Im Rahmen unserer Website kannst Du sie direkt ausprobieren.

### Forum / Submission Plattform

  * Crowdsourcing: Um die bisherigen und alle zukünftigen Einreichungen verifizieren zu können, sind wir auf Eure Hilfe angewiesen! Damit dies möglich ist, haben wir mit dem heutigen Tag die Einreichungen der Community übergeben und ein Forum eingerichtet. In diesem könnt Ihr über einen Voting-Mechanismus bestätigen, ob Ihr die entsprechende Einreichung für valide haltet und sie somit in das Cahoots-System übernommen werden soll. Die abschließende Beurteilung wird dabei von Moderatoren übernommen.
  * Submission Plattform: Ein Verbindungsvorschlag kann über unsere [Website](http://cahoots.pw) eingereicht werden. Dabei übernimmt die [Proposal](https://github.com/getcahoots/proposal) _Web Component_ die Aufnahme der Daten und überträgt diese schließlich an unsere [Submission Plattform](https://github.com/getcahoots/submission). Diese formatiert die entsprechenden Daten und überträgt sie im Anschluss direkt an unsere Community - dem [Cahoots Forum](https://forum.cahoots.pw).

### OpenAPI

  * Etablierung einer Datenbank-basierten Persistierung: Die Daten werden nun im Rahmen eines Datenbanksystems gehalten.
  * RESTful API: Uns liegt am Herzen, dass die Daten aus Cahoots auch für Eure eigenen Applikationen genutzt werden können. Aus diesem Grund haben wir eine offene RESTful API konzipiert, deren Dokumentation Ihr in dem [Wiki](https://github.com/getcahoots/api/wiki) des [Projekt-Repositorys](https://github.com/getcahoots/api) finden könnt.
  * Client-Bibliothek: Für eine simplifizierte Interaktion mit der API haben wir den [api-client](https://github.com/getcahoots/api-client) entwickelt. Eine JavaScript-basierte Abstraktionsbibliothek, die Euch die entsprechenden Funktionalitäten der RESTful API als Services zur Verfügung stellt.

### Kommunikation

  * Twitter: Wir haben unseren Twitter-Account umbenannt: [@getcahoots](https://twitter.com/getcahoots).
  * GitHub: Wir wollen Transparenz fördern und fangen da auch bei uns selbst an. Wir leben OpenSource. Das ist auch der Grund, warum Du alle unsere Projekte in der GitHub Organisation [getcahoots](https://github.com/getcahoots) finden kannst. Pull Requests sind natürlich herzlich Willkommen.
  * IRC: Für die direkte Kommunikation mit Euch haben wir einen IRC-Channel im Freenode eingerichtet. Über [#cahoots.pw](http://webchat.freenode.net/?randomnick=1&channels=cahoots.pw) kannst Du mit dem Team und allen Mitstreitern in Kontakt treten. Bist Du mal nicht im Raum, so kannst Du die gesamte Kommunikation über unsere [Logfiles](http://caiifr.de:9091/cahoots.pw/latest) nachlesen.