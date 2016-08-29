# Debian 8 SolarNode based networking

Networking is managed by `systemd-networkd`.

## WiFi configuration

To support WiFi connections the `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf` file must be configured with the SSID to connect to and the password to connect with. An example file looks like this:

```
network={
    ssid="ssid"
    #psk="passphrase"
    psk=2b1d17284c5410ee5eaae7151290e9744af2182b0eb8af20dd4ebb415928f726

    # if the SSID is hidden, add
    #scan_ssid=1
}
```

Then the `wpa_supplicant@wlan0` service must be enabled and started:

```sh
systemctl enable wpa_supplicant\@wlan0
systemctl start wpa_supplicant\@wlan0
```

## Network ping plugin support

To support the **Network Ping Control** plugin, the **solar** user can be granted permission to restart networking on connectivity issues. This can be useful on unreliable networks (WiFi, cellular, etc.).

Using `sudo`, create a `/etc/sudoers.d/solarnode` file with:

```
solar ALL = (root) NOPASSWD: /bin/systemctl status systemd-networkd, \
	/bin/systemctl restart systemd-networkd
```

This will allow the **solar** user to run `systemctl` with either the **status** or **restart** actions on the **systemd-networkd** service, like this:

```sh
sudo systemctl status systemd-networkd
```

Then the **HTTP Ping** component can be configured, for example, with a **Command toggle off** value of `sudo /bin/systemctl restart systemd-networkd` and optionally a **Command toggle on** value of `sudo /bin/systemctl status systemd-networkd` to have the output logged.
