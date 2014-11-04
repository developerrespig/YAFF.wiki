### Class diagramm

TODO

### FHEM Service

Implements the methods which should fetch information from FHEM via the provided API. Therefor they make a Request to the api and parse the information as a JSON in the Browser so that AJAX Request can be made to YAFF without client connection to FHEM. This makes it possible to use YAFF when you are not in the same network like the FHEM machine.