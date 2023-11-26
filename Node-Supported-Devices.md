This page describes the list of devices and protocols SolarNode is known to have support for.

<table>
<tr>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.bacnet"><img src="images/integrations/bacnet-logo.svg" alt="BACnet logo" width="200"></a>
	</td>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.canbus"><img src="images/integrations/canbus-logo.svg" alt="CAN logo" width="150"></a>
	</td>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.dnp3"><img src="images/integrations/dnp-logo.svg" alt="DNP logo" width="200"></a>
	</td>
</tr>
<tr>
	<td>
		<a href="https://github.com/evidentlimited/solarnetwork-loxone"><img src="images/integrations/loxone-logo.svg" alt="Loxone logo" width="200"></a>
	</td>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.modbus"><img src="images/integrations/modbus-logo.svg" alt="Modbus logo" width="200"></a>
	</td>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.mbus"><img src="images/integrations/mbus-logo.svg" alt="M-Bus logo" width="200"></a>
	</td>
</tr>
<tr>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.gpiod"><img src="images/integrations/gpio.png" alt="GPIO" width="194"></a>
	</td>
	<td>
		<a href="https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.owm"><img src="images/integrations/openweathermap-logo.svg" alt="OpenWeatherMap logo" width="200"></a>
	</td>
</tr>
</table>

# Multi-purpose data collection

 * [Advantech ADAM 411x](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.advantech.adam)
   — collect data from any analogue or digital sensor supported by the ADAM 4117/4118 input module
 * [BACnet](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.bacnet)
   — collect data from BACnet/IP devices
 * [CAN Bus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.canbus)
   — collect data from CAN Bus devices (such as vehicles)
 * [DNP3 Server (Outstation)](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.dnp3)
   — publish data collected by other plugins and controls as a DNP3 Outstation, for DNP3 clients to connect to and control
 * [GPIO](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.gpiod)
   — read and write digital general-purpose I/O lines
 * [Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.modbus)
   — collect data from any Modbus compatible device, over RS-485 (RTU) or TCP/IP
 * [Modbus Server](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.modbus.server)
   — publish data collected by other plugins and controls as a Modbus TCP Server, for Modbus clients to connect to and control
 * [M-Bus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.mbus)
   — collect data from any M-Bus compatible device, both wired or wireless (via M-Bus wireless transceiver)
 * [Numato USB GPIO](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.numato.usbgpio)
   — read and write analog and digital general-purpose I/O lines
 * [Loxone Miniserver](https://github.com/evidentlimited/solarnetwork-loxone/)
   — collect data from devices connected to a Loxone miniserver
 * [OS statistics](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.os.stat)
   — collect operating statistics like CPU/RAM/disk utilization

# Electricity monitoring

 * Owl CM160 wireless amp meter, via RFXCOM's RFXtrx433 USB transceiver
 * [Carrel-Electrade watt meters](https://www.carrel-electrade.co.nz/metering.htm)
 * Cent-a-meter wireless amp meter, via RFXCOM's RFXtrx433 USB transceiver
 * [Deson Electric](http://www.desongroup.com/) / [Eastron Group](http://www.eastrongroup.com/) SDM 120/220/630 series Wh meters
 * [eGauge](https://www.egauge.net/) energy meters
 * [Electro Industries/GaugeTech Shark 100 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.eig.shark100) energy meter
 * [Elkor WattsOn](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.elkor.wattson) energy meter
 * [Hsiang Cheng](http://www.hc.com.tw/) EM 5610/5630 series Wh meters
 * Schneider Electric
   [iEM3255 series](https://www.schneider-electric.com/en/product/A9MEM3255/),
   [ION6200 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.schneider.ion6200),
   [PM3200 series](https://www.schneider-electric.com/en/product-range/61274-powerlogic-pm3000-series/),
   [PM5100 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.schneider.pm5100)
   energy meters
 * [Tesla Powerwall](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.tesla.powerwall) battery
 * [SunSpec Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sunspec.meter) compatible energy meters

# Solar photovoltaic electricity generation

 * Advanced Energy [250TX series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.ae.ae250tx)
   and [500NX series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.ae.ae500nx) inverters
 * [CanadianSolar 50KTL-CT series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.csi.ktl) inverters
 * [Enasolar inverter range](http://www.enasolar.net/products)
 * Morningstar TS-45 charge controller
 * Outback MX60 charge controller
 * [SMA inverter range](http://www.sma-australia.com.au/en_AU/products/solar-inverters.html)
 * [SMA WebBox](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sma.webbox)
   — collect data from SMA inverters and sensor devices connected to a WebBox
 * [Solectria PVI-3800 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.yaskawa.pvi3800) inverters
 * [Solectria PVI-14-36TL series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.yaskawa.pvitl) inverters
 * [SunSpec Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sunspec.inverter) compatible inverters
 * Xantrex inverter range, via freeware GT-View application

# Environment sensors

 * [AMS TSL2591](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.ams.tsl2591) light sensor
 * [GSS CozIR](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.gss.cozir) CO<sub>2</sub>, temperature, and humidity sensor
 * [SMA Sunny Sensorbox](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sma.webbox)
   — via an SMA WebBox
 * [WeatherFlow Tempest](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.weatherflow.tempest) weather station

# Electricity grid market price

 * New Zealand Wholesale Information Trading System

# Weather observation

 * [New Zealand Metservice](http://www.metservice.com/)
 * [OpenWeatherMap](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.owm)
 * [Solcast](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.solcast)
 * [Weather Channel](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.ibm.wc)
 * [WeatherFlow Tempest](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.weatherflow.tempest) weather station
 * [Yr](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.weather.yr)

# Switches and control devices

 * [Automation Direct ClickPLC](http://www.automationdirect.com/clickplcs/)
 * [BACnet](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.bacnet)
   — set arbitrary object properties on BACnet/IP devices
 * [DNP3 Server (Outstation)](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.dnp3)
   — publish data collected by other plugins and controls as a DNP3 Outstation, for DNP3 clients to connect to and control
 * [GPIO](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.gpiod)
   — read and write digital general-purpose I/O lines
 * [LATA switch](http://sourceforge.net/projects/lata/)
   — toggle switches on/off
 * [LC Tech Relay](https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.control.lctech.relay)
   — toggle a relay open/closed
 * [Loxone Miniserver](https://github.com/evidentlimited/solarnetwork-loxone/)
   — set Loxone control values
 * [Modbus control](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.modbus)
   — set arbitrary Modbus register string/number values
 * [Modbus Server](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.io.modbus.server)
   — publish data collected by other plugins and controls as a Modbus TCP Server, for Modbus clients to connect to and control
 * [Modbus switch](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.modbus.toggle)
   — toggle a Modbus _coil_ type register on/off
 * [Motion camera detection](https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.control.camera.motion)
   — detect motion from a video camera as image snapshots, and take snapshots on demand
 * [Numato USB GPIO](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.numato.usbgpio)
   — read and write analog and digital general-purpose I/O lines
 * [SMA Power Control Module](http://www.sma-australia.com.au/en_AU/products/accessories.html)
   — control the maximum power output of SMA inverters
 * [Stabiliti 30C Power Control System](https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.control.stabiliti30c)
   — collect metering data and perform on-demand load management (such as load shedding)

# GPS

 * [GPSd](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.gps.gpsd)
   — collect GPS telemetry data
