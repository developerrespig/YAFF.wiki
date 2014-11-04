### Class diagramm

TODO

### FHEM Service

Implements the methods which should fetch information from FHEM via the provided API. Therefor they make a Request to the api and parse the information as a JSON in the Browser so that AJAX Request can be made to YAFF without client connection to FHEM. This makes it possible to use YAFF when you are not in the same network like the FHEM machine.

**Examples**

**Get Temperature Values from FHEM in specific timerange**

Parameters:
get log_datenbank - webchart 2014-11-04_00:00:00 2014-11-05_00:00:00 WetterDresden timerange TIMESTAMP temp_c

URL:
141.56.131.26:8083/fhem?cmd=get log_datenbank - webchart 2014-11-04_00:00:00 2014-11-05_00:00:00 WetterDresden timerange TIMESTAMP temp_c&XHR=1