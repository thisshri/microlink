# Wake on UDP

Send `WAKE` to an ESP32-S3 over your Tailscale network (or your LAN), and it pulses a
GPIO pin and lights its onboard LED green. You can trigger a device remotely without
opening ports on your router.

This builds on MicroLink's `basic_connect` example.

## What this adds

- A UDP listener on port **4242**
- A **500 ms pulse (3.3 V) on GPIO 4** when a message starting with `WAKE` arrives
- The onboard RGB LED lights **green** for the length of the pulse
- The `espressif/led_strip` component, which drives the LED

The original example's messaging on port 9000 still works.

## Hardware

- An ESP32-S3 board with octal PSRAM (tested configuration: 16 MB flash, 8 MB PSRAM)
- GPIO 4 as the output. It is a 3.3 V logic signal, so use a relay module, transistor or
  optocoupler to switch anything else.
- The onboard RGB LED on GPIO 48

Do not move the output to GPIO 26-37. These pins are wired to flash and PSRAM, and using
GPIO 26 makes the board reboot in a loop.

If the LED stays dark, your board may have it on GPIO 38 (DevKitC-1 v1.1). Change
`RGB_LED_GPIO` in [main/main.c](main/main.c).

## Setup

You need ESP-IDF (tested with v6.1.1) and Tailscale on the computer you send from.

1. Add your credentials:

   ```sh
   cd examples/basic_connect
   cp sdkconfig.credentials.example sdkconfig.credentials
   ```

   Edit `sdkconfig.credentials` with your WiFi name, password and Tailscale auth key.
   Git ignores this file. Never commit it.

2. Build and flash:

   ```sh
   idf.py build flash monitor
   ```

   These settings are only applied when `sdkconfig` is first created. If you already have
   one, delete it and build again, or use `idf.py menuconfig`.

3. In the serial log, wait for these lines and note the VPN IP:

   ```
   WAKE: UDP listener ready on port 4242
   main: Connected! VPN IP: 100.x.y.z
   ```

## Usage

From a computer on the same tailnet:

```sh
echo -n "WAKE" | nc -u -w1 <ESP32_TAILSCALE_IP> 4242
```

On the same WiFi network you can use the board's local IP instead.

The log shows `WAKE received!`, GPIO 4 goes high for half a second and the LED flashes
green. The sender gets no reply.

To change the port or pulse length, edit `UDP_PORT` or `PULSE_MS` in
[main/main.c](main/main.c).

## Security

There is no password. Anyone who can reach port 4242 on your LAN or tailnet can trigger
the pulse. Tailscale ACLs can limit who reaches it over the tailnet, but they do not apply to
traffic from your LAN. Add a secret to the message before you connect this to anything
important.
