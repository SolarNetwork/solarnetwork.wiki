This page describes the list of devices the SolarNode framework is known
to have support for.

# Multi-purpose data collection

 * [Advantech ADAM 411x](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.advantech.adam)
   — collect data from any analogue or digital sensor supported by the ADAM 4117/4118 input module
 * [Generic Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.modbus)
   — collect data from any Modbus compatible device, over RS-485 (RTU) or TCP/IP
 * [Loxone Miniserver](https://github.com/evidentlimited/solarnetwork-loxone/) 
   — collect data from devices connected to a Loxone miniserver
 * [OS statistics](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.os.stat)
   — collect operating statistics like CPU/RAM/disk utilization

# Electricity consumption

 * Owl CM160 wireless amp meter, via RFXCOM's RFXtrx433 USB transceiver
 * [Carrel-Electrade watt meters](https://www.carrel-electrade.co.nz/metering.htm)
 * Cent-a-meter wireless amp meter, via RFXCOM's RFXtrx433 USB transceiver
 * [Deson Electric](http://www.desongroup.com/) / [Eastron Group](http://www.eastrongroup.com/) SDM 120/220/630 series Wh meters
 * [eGauge](https://www.egauge.net/) energy meters
 * [Electro Industries/GaugeTech Shark 100 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.eig.shark100) energy meter
 * [Hsiang Cheng](http://www.hc.com.tw/) EM 5610/5630 series Wh meters
 * Schneider Electric 
   [iEM3255 series](https://www.schneider-electric.com/en/product/A9MEM3255/), 
   [ION6200 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.schneider.ion6200),
   [PM3200 series](https://www.schneider-electric.com/en/product-range/61274-powerlogic-pm3000-series/),
   [PM5100 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.schneider.pm5100)
   energy meters
 * [SunSpec Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sunspec.meter) compatible energy meters

# Solar photovoltaic electricity generation

 * [Advanced Energy 250TX series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.ae.ae250tx) inverters
 * [CanadianSolar 50KTL-CT series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.csi.ktl) inverters
 * [Enasolar inverter range](http://www.enasolar.net/products)
 * Morningstar TS-45 charge controller
 * Outback MX60 charge controller
 * [SMA inverter range](http://www.sma-australia.com.au/en_AU/products/solar-inverters.html)
 * [Solectria PVI-3800 series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.yaskawa.pvi3800) inverters
 * [Solectria PVI-14-36TL series](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.yaskawa.pvitl) inverters
 * [SunSpec Modbus](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.datum.sunspec.inverter) compatible inverters
 * Xantrex inverter range, via freeware GT-View application
 
# Electricity grid market price

 * New Zealand Wholesale Information Trading System
 
# Weather observation

 * [New Zealand Metservice](http://www.metservice.com/)
 * [OpenWeatherMap](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.weather.owm)
 * [Weather Channel](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.weather.ibm.wc)
 * [Weather Underground](https://www.wunderground.com/)
 * [Yr](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.weather.yr)

# Switches and control devices

 * [Automation Direct ClickPLC](http://www.automationdirect.com/clickplcs/)
 * [LATA switch](http://sourceforge.net/projects/lata/)
   — toggle switches on/off
 * [Loxone Miniserver](https://github.com/evidentlimited/solarnetwork-loxone/)
   — set Loxone control values
 * [Modbus control](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.modbus)
   — set arbitrary Modbus register string/number values
 * [Modbus switch](https://github.com/SolarNetwork/solarnetwork-node/tree/develop/net.solarnetwork.node.control.modbus.toggle)
   — toggle a Modbus _coil_ type register on/off
 * [SMA Power Control Module](http://www.sma-australia.com.au/en_AU/products/accessories.html)
   — control the maximum power output of SMA inverters
