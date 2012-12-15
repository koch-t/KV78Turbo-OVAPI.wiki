======
This is the documentation for the REST api provided by this code and offered on http://v0.ovapi.nl/
Requests
-----------------
KV78Turbo is build upon  [passtime](wiki/passtime)'s. These are expected times at which a timingpoint is passed.
Requesting this data is done in several ways
* Per [timingpoint](wiki/TimingPointCode)
* Per [stoparea](wiki/StopAreaCode)
* Per [Line](wiki/Line)
* Per [Journey](wiki/Journey)

Etiquette
-----------------
* When requesting multiple objects at the same time, use a comma separated request
* Use gzip compression to keep bandwith used lower
* Don't request too much data. Instead ask for a KV78Turbo license from secretariaat@openov.nl and run this code yourself. This includes automatic scraping of the same timingpoints in a small interval.
* Set a user-agent, this enables us to quickly detect malicious activity and probably will avoid a premature ban-hammer

The following applies not to GVB, HTM and Veolia Haaglanden. But still we recommend you to obtain a license from OpenOV and get a (free) KV78 feed yourself, if you're interested in analyzing punctualities:
* On the data is the [GOVI license](http://openov.nl/license/GOVI-1.0-TravelInfo) applicable. 
* It is not allowed to store data for over 30 minutes.
* This data is not suitable for analyzing the performance of the operators.