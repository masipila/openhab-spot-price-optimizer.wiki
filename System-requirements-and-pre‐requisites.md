# System requirements and other pre-requisites

System requirements vary between versions 3.x and 4.x of this solution.

## System requirements for 3.x
* openHAB 4 must be up and running
  * [Easiest way to install openHAB is to use the pre-configured openHABian operating system image](https://www.openhab.org/docs/installation/openhabian.html)
  * Note: It is recommended to use a server with at least 4 GB of memory and use a 64-bit operating system
  * `npm` package manager must be installed on your openHAB server. If you use openHABian operating system image, you can install `npm` by enabling Node-RED in openHABian configuration tool.  
* influxDB 2.x database must be up and running.
  * If you are using openHABian operating system image, you can install influxDB in openHABian configuration tool.
  * Create an influxDB _user_, _organization_ and a _bucket_ (database is called a bucket in InfluxDB 2.x) and ensure you have a _token_ with read and write permissions to your bucket.
  * Note: It is recommended to run the InfluxDB on some other server than a Raspberry Pi because the write operations might eventually wear the SD card until it corrupts.
* JSScripting add-on must be enabled. openHAB 4.x ships with JSScripting enabled by default so you don't need to install this separately.
* XSLT Transformation add-on must be installed in openHAB settings.
* JSONPath Transformation add-on must be installed in openHAB settings.
* InfluxDB Persistence add-on must be installed and configured in openHAB settings.
* InfluxDB must be configured as the default persistence service in openHAB settings.
* [Download xml2json.xsl](https://www.bjelic.net/2012/08/01/coding/convert-xml-to-json-using-xslt/) and save it as `transform/xml2json.xsl` in the openHAB configuration directory (`/etc/openhab` if you are using openHABian). **Ensure that the openhab user has read access to this file!** 

## System requirements for 4.x
* openHAB 4 must be up and running
  * [Easiest way to install openHAB is to use the pre-configured openHABian operating system image](https://www.openhab.org/docs/installation/openhabian.html)
  * Note: It is recommended to use a server with at least 4 GB of memory and use a 64-bit operating system
  * `npm` package manager must be installed on your openHAB server. If you use openHABian operating system image, you can install `npm` by enabling Node-RED in openHABian configuration tool.  
* Your persistence service (database) must support writing timeseries with future timestamps. InfluxDB 2.x is recommended, but other peristence services should work as well. InfluxDB specific instructions below:
  * If you are using openHABian operating system image, you can install influxDB in openHABian configuration tool.
  * Create an influxDB _user_, _organization_ and a _bucket_ (database is called a bucket in InfluxDB 2.x) and ensure you have a _token_ with read and write permissions to your bucket.
  * InfluxDB Persistence add-on must be installed and configured in openHAB settings.
  * InfluxDB must be configured as the default persistence service in openHAB settings.
  * Note: It is recommended to run the InfluxDB on some other server than a Raspberry Pi because the write operations might eventually wear the SD card until it corrupts.
* JSScripting add-on must be enabled. openHAB 4.x ships with JSScripting enabled by default so you don't need to install this separately.
* [You have installed and configured an openHAB Binding which stores the electricity prices and have confirmed that the price data is available in your database.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Electricity-prices-with-openHAB-Bindings)
* [If you're planning to optimize the heating of your house, you need to have installed and configured an openHAB Binding which stores the weather forecast data and have confirmed that the foreacast data is available in your database.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Weather-forecast-with-openHAB-Bindings)

# Entso-E API token and bidding zone
The spot prices are read from the Entso-E Transparency Platform API.
* [Request a free personal API token from Entso-E service desk](https://transparency.entsoe.eu/content/static_content/Static%20content/web%20api/Guide.html#_authentication_and_authorisation).
* For users of version 3.x: [Identify the _bidding zone_ code for the area you live in](https://eepublicdownloads.entsoe.eu/clean-documents/EDI/Library/Market_Areas_v2.1.pdf). For example Finland's bidding zone is `10YFI-1--------U`.
* For users of version 4.x: The bidding zone can be selected from openHAB user interface so you don't need to check it from the PDF file linked above.

# Test InfluxDB persistence with your Items
* Two Items, `HeatPumpCompressor` and `BoilerPower` are created in the separate step-by-step examples. 
* Toggle your switch Item on/off for a couple of times. 
* Log in to your Influx DB Data Explorer and verify that you are able to see the Item state changes that openHAB persistence layer has written there.
* Influx Data Explorer can be accessed with a web browser from the port 8086 of your InfuxDB server, see a screenshot below.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/911c5c68-0d8f-4a7c-adc7-9f537f386ac8)

# Verify that you are able to view openHAB log entries
* If you are using openHABian operating system image, you can install Frontail log viewer with the openHABian configuration tool. 
   * Frontail allows you to view logs with a web browser from port 9001 of your openHAB server.
* If you don't use Frontail, you can always view the openHAB log files from the command line.
   * If you are using openHABian operating system image, the logs are located in `/var/log/openhab`
* Verify that you are able to see the log entries when you toggle your switch Item on/off.
* [Learn more: logging in openHAB](https://www.openhab.org/docs/administration/logging.html)
