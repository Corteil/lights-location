# lights-location

One small page that reads a phone's position and hands it to a set of lights on
the home network, so they can work out sunset.

Browsers only give a position to https pages, and the lights serve plain http.
The lights' own page links here; this page rounds the position to about 1 km and
goes straight back. Nothing is stored or sent anywhere else, and it will only
hand the position to an address on the home network.
