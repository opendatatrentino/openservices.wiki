In CKAN, nelle "resources" ci sono i seguenti due campi mimetype e format.
Questi due possono essere mappati 1:1 con DCAT-AP
 
Manca invece il charset (che è stato dimenticato anche in DCAT-AP)

I valori da usare sono quindi: 
Web Services: 
Web Service REST/JSON  		MimeType = application/json		format=JSON
Web Service REST/GEOJSON 	MimeType = application/vnd.geo+json	format=GEOJSON
Web Service REST/CSV  		MimeType = application/csv		format=CSV
Web Service WMS/WFS		MimeType = application/gml+xml		format=WMS

File "fisici" (in locale o linkati esternamente)
SHAPE FILE (in generale file binary) 	MimeType = application/octet-stream		format=SHP
TEST FILE (CSV, TSV, etc)  		MimeType = text/csv				format=CSV


