_This is a copy of the old documentation, last edited on 02.11.2012. The document may not match the current state of the code._

h1. MevaGeobase

In der Geobase befinden sich zum einen Domain-Klassen für geografische Objekte (Koordinaten, POIs, Polylines...) die oft auch ein paar grundlegende Algorithmen enthalten, und zum anderen UI-Komponenten für die Darstellung und Interaktion mit Karten.

h2. Domain-Klassen

Die Domain-Klassen enthalten nicht nur räumliche, sondern auch zeitliche Dinge. Folgende Value-Klassen gibt es schon:

* Address
* Distance
* Duration
* ImageUrl
* LatLon
* LatLonRect
* Timestamp

Sobald unsere Datenmengen größer werden, könnte es sinnvoll oder gar nötig werden, Serverseitig in der Datenbank echte Geo-Funktionalitäten zu nutzen. Das sollte dann recht einfach möglich sein, ohne am Client oder der Kommunikation etwas zu ändern. Für generierte Klassen eine handgeschriebene Datenbankanbindung zu schaffen wird aber derzeit von Meva noch nicht direkt unterstützt.

h2. UI (Karten)

Das Interface *MapViewer* bietet eine einheitliche API zur Arbeit mit Karten auf allen von Meva unterstützten Plattformen. Die Schnittstelle ist eine eigenentwicklung, d.h. sie ist nicht identisch mit der Schnittstelle irgendeiner vorhandenen Kartenbibliothek. Das ermöglicht, die Meva-spezifischen Datentypen (siehe Liste oben) direkt in der API zu nutzen, und sorgt für _Gerichtigkeit_ zwischen den Implementierungen, d.h. keine einzelne beeinflusst das Design der Schnittstelle so, dass die anderen dadurch vernachlässigt werden.

h3. Features

Features, die in die erste Version von MapViewer eingehen sollen:

* Controlling (programmatischer Pan, Zoom und Abfrage dieser Werte)
* Layerverwaltung
** Tile-Layer (z.B. OSM)
** Vektor-Layer
* Marker
* Interkationen / Events
** Pan
** Zoom
** Klick / Doppelklick auf Karte oder Marker

Damit bliebe für die Zukunft - und somit für weitere Versionen - noch folgendes offen:

* Marker (optinal bewegt)
** eigene Position
** mit Serveranbindung (Tracking, ggf. mit Bewegungsvorhersage, wie in den Überlegungen damals im Wald)
* Große Markermengen (an unseren Server angebunden, mit Clustering)
** Wikipedia
** OSM Features (z.B. alle Aldi-Filialen)
** Bearbeitbare Markermengen aus unsere DB (z.B. Radwegprobleme)
* Polylines
** Gebündelte Linienwege (auch für z.B. Wanderwege geeignet)
** Routingdarstellung

h3. Implementierungen

Im Web, also in GWT, kommt OpenLayers zum Einsatz. Es wäre möglich gewesen, mittels Mapstraction alle nennenswerten JS-Karten auf einmal einzubinden, aber darauf wurde verzichtet, da die weitere Indirektionsebene Dinge komplexer und langsamer macht, und derzeit kein Bedarf für Alternative Kartentechnologien im Web absehbar ist. Sollte sich ein solcher Bedarf zeigen, können weitere Adapter für das MapVierwer-Interface geschrieben werden.

Auf Android muss noch die Ideale Komponente gefunden wertden. Eventuell kommt Osmdroid zum Einsatz. Noch zu klären ist, wie weit dies wirklich ein Dropin-Replacement für Google Maps ist, bzw. was es mit dem "GoogleWrapper":http://code.google.com/p/osmdroid/wiki/HowToUseGoogleWrapper auf sich hat. Das Projekt wird zwar oft verwendet und hat uns bisher nicht enttäuscht, aber es scheint doch sehr schlecht gewartet zu sein. Wenn es nichts besseres gibt, müssten wir das wohl übernehmen.

Unter iOS haben alle nennenswerten Implementierungen die selbe MapKit-Schnittstelle.

Für eine ferne, traumhafte Zukunft wäre es denkbar, eine performante Implementuerung in C und OpenGL zu schreiben. Diese könnte zwar unter Android, Java SE und iOS relativ direkt genutzt werden, aber es würde sich natürlich anbieten, dafür Wrapper mit den Schnittstellen von MapViewer und MapKit bereitzustellen (Für Java SE, siehe "hier":http://www.opengl.org/discussion_boards/showthread.php/168449-Java-to-C-to-OpenGL?s=e2cf83c78d3f94a65cc71bc65d241586&p=1187927&viewfull=1#post1187927 ). Somit könnte auch diese einfach in bestehende Anwendungen integriert werden._

# MevaGeobase

In der Geobase befinden sich zum einen Domain-Klassen für geografische Objekte (Koordinaten, POIs, Polylines...) die oft auch ein paar grundlegende Algorithmen enthalten, und zum anderen UI-Komponenten für die Darstellung und Interaktion mit Karten.

## Domain-Klassen

Die Domain-Klassen enthalten nicht nur räumliche, sondern auch zeitliche Dinge. Folgende Value-Klassen gibt es schon:

* Address
* Distance
* Duration
* ImageUrl
* LatLon
* LatLonRect
* Timestamp

Sobald unsere Datenmengen größer werden, könnte es sinnvoll oder gar nötig werden, Serverseitig in der Datenbank echte Geo-Funktionalitäten zu nutzen. Das sollte dann recht einfach möglich sein, ohne am Client oder der Kommunikation etwas zu ändern. Für generierte Klassen eine handgeschriebene Datenbankanbindung zu schaffen wird aber derzeit von Meva noch nicht direkt unterstützt.

## UI (Karten)

Das Interface *MapViewer* bietet eine einheitliche API zur Arbeit mit Karten auf allen von Meva unterstützten Plattformen. Die Schnittstelle ist eine eigenentwicklung, d.h. sie ist nicht identisch mit der Schnittstelle irgendeiner vorhandenen Kartenbibliothek. Das ermöglicht, die Meva-spezifischen Datentypen (siehe Liste oben) direkt in der API zu nutzen, und sorgt für _Gerichtigkeit_ zwischen den Implementierungen, d.h. keine einzelne beeinflusst das Design der Schnittstelle so, dass die anderen dadurch vernachlässigt werden.

### Features

Features, die in die erste Version von MapViewer eingehen sollen:

* Controlling (programmatischer Pan, Zoom und Abfrage dieser Werte)
* Layerverwaltung
 * Tile-Layer (z.B. OSM)
 * Vektor-Layer
* Marker
* Interkationen / Events
 * Pan
 * Zoom
 * Klick / Doppelklick auf Karte oder Marker

Damit bliebe für die Zukunft - und somit für weitere Versionen - noch folgendes offen:

* Marker (optinal bewegt)
 * eigene Position
 * mit Serveranbindung (Tracking, ggf. mit Bewegungsvorhersage, wie in den Überlegungen damals im Wald)
* Große Markermengen (an unseren Server angebunden, mit Clustering)
 * Wikipedia
 * OSM Features (z.B. alle Aldi-Filialen)
 * Bearbeitbare Markermengen aus unsere DB (z.B. Radwegprobleme)
* Polylines
 * Gebündelte Linienwege (auch für z.B. Wanderwege geeignet)
 * Routingdarstellung

### Implementierungen

Im Web, also in GWT, kommt OpenLayers zum Einsatz. Es wäre möglich gewesen, mittels Mapstraction alle nennenswerten JS-Karten auf einmal einzubinden, aber darauf wurde verzichtet, da die weitere Indirektionsebene Dinge komplexer und langsamer macht, und derzeit kein Bedarf für Alternative Kartentechnologien im Web absehbar ist. Sollte sich ein solcher Bedarf zeigen, können weitere Adapter für das MapVierwer-Interface geschrieben werden.

Auf Android muss noch die Ideale Komponente gefunden wertden. Eventuell kommt Osmdroid zum Einsatz. Noch zu klären ist, wie weit dies wirklich ein Dropin-Replacement für Google Maps ist, bzw. was es mit dem [GoogleWrapper](http://code.google.com/p/osmdroid/wiki/HowToUseGoogleWrapper) auf sich hat. Das Projekt wird zwar oft verwendet und hat uns bisher nicht enttäuscht, aber es scheint doch sehr schlecht gewartet zu sein. Wenn es nichts besseres gibt, müssten wir das wohl übernehmen.

Unter iOS haben alle nennenswerten Implementierungen die selbe MapKit-Schnittstelle.

Für eine ferne, traumhafte Zukunft wäre es denkbar, eine performante Implementuerung in C und OpenGL zu schreiben. Diese könnte zwar unter Android, Java SE und iOS relativ direkt genutzt werden, aber es würde sich natürlich anbieten, dafür Wrapper mit den Schnittstellen von MapViewer und MapKit bereitzustellen (Für Java SE, siehe [hier](http://www.opengl.org/discussion_boards/showthread.php/168449-Java-to-C-to-OpenGL?s=e2cf83c78d3f94a65cc71bc65d241586&p=1187927&viewfull=1#post1187927) ). Somit könnte auch diese einfach in bestehende Anwendungen integriert werden.