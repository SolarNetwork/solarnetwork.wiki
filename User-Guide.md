This page describes how to make use of SolarNetwork.

> :star: We are working hard on a new [SolarNode Handbook][handbook], packed full of helpful
> information on how to get starting using SolarNode. It is an ongoing effort, but check it out
> for the most up-to-date information.

# Create a SolarNetwork account

You will need to [create an account with SolarNetwork][register] to get started. All you need to
provide is your name, email, and password. Once registered you can [log in to SolarNetwork][login].

# Deploy a SolarNode device

SolarNode is the distributed "edge" component of the SolarNetwork platform that collects data from
solar inverters, energy meters, building management systems, and more. SolarNode typically runs on
small, low-power devices such as a [Raspberry Pi][rpi]. The fastest way to get started is to
download a [ready-to-go operating system image](Node-Prebuilt-Images) for the device you plan to use
for your SolarNode.

# Add a SolarNode

To add a SolarNode device to your account, you must generate an invitation on the [My
Nodes][my-nodes] page. You can then copy the invitation code and [paste it into the SolarNode setup
screen][associate] to associate the node with your account. Once associated, any data the node
collects will be accessible via the [SolarNetwork API][api].


[api]: API-Developer-Guide
[associate]: SolarNode-Associate
[handbook]: https://solarnetwork.github.io/solarnode-handbook/users/
[login]: https://data.solarnetwork.net/solaruser/login.do
[my-nodes]: https://data.solarnetwork.net/solaruser/u/sec/my-nodes
[rpi]: https://www.raspberrypi.com/
[register]: https://data.solarnetwork.net/solaruser/register.do
