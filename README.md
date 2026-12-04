# XIAO Soil Moisture Monitor: low power ESPHome firmware

A modified version of the [stock Seeed Studio ESPHome firmware](https://github.com/Seeed-Studio/xiao-esphome-projects/tree/main/projects/xiao-soil-moisture-monitor) for the XIAO Soil Moisture Monitor (XIAO ESP32-C6).

It works the same way as the stock firmware (same sensors, LEDs, button and calibration), but it uses about **19 times less power**. On one AA cell it lasts about **4 months** instead of about **1 week**.

## What is different from stock

- **Sleeps right after sending.** The stock firmware keeps WiFi on for 2 minutes after every wake-up. This one sends the reading to Home Assistant and goes back to sleep after about 5 seconds.
- **Dry soil is checked every 30 minutes** (stock: every 15 minutes). Almost dry soil is still checked every hour and normal soil every 8 hours, like stock.
- **Faster WiFi connect.** `fast_connect` skips the network scan.
- **Button still works.** If you wake the sensor with the button, it stays awake for 30 seconds so you can do a single press (moisture check) or a triple press (calibration).
- **Safety net.** If something goes wrong, the sensor goes to sleep after 60 seconds anyway (stock: 120 seconds).

## Power use

### How it was measured

Current and voltage were measured at the battery terminals 20 times per second, with a 1.5 V AA cell. The sensor was in dry soil, which is the worst case because that is when it reports most often.

In dry soil the stock firmware reports every 17 minutes (15 minutes of sleep plus 2 minutes awake). The low power firmware reports every 30 minutes.

### Results

|                              | Stock               | Low power          |
|------------------------------|---------------------|--------------------|
| Awake time per report        | 121 s               | 5.5 s              |
| Energy per report            | 15.4 J              | 1.05 J             |
| Average power                | 15.3 mW             | 0.79 mW            |
| Average current at 1.5 V     | 10.3 mA             | 0.53 mA            |
| Energy per day               | 1325 J              | 68 J               |

Most of the saving comes from the shorter awake time: one report uses about 15 times less energy than stock. Reporting every 30 minutes instead of every 15 adds to that.

### Battery life

A good AA alkaline cell gives about 2.5 Wh in practice (2.0 Wh in a bad case, 3.0 Wh in a good case).

| Usable battery energy | Stock    | Low power |
|-----------------------|----------|-----------|
| 2.0 Wh (low)          | 5.4 days | 106 days  |
| 2.5 Wh (typical)      | 6.8 days | 133 days  |
| 3.0 Wh (high)         | 8.1 days | 159 days  |

These numbers are for a sensor that stays in dry soil all the time. In wetter soil it reports less often, so the battery lasts longer. The stock firmware draws high current for 2 minutes at a time, which alkaline cells handle badly, so its real battery life is probably a bit shorter than shown.

## How to install

You need [ESPHome](https://esphome.io/guides/installing_esphome.html), either as the Home Assistant add-on or installed on your computer.

1. Copy `xiao-soil-moisture-monitor.yaml` to your ESPHome folder.
2. Copy `secrets.yaml.example` to `secrets.yaml` and put in your WiFi name and password. If you use the Home Assistant add-on, add `wifi_ssid` and `wifi_password` to its existing secrets file instead.
3. Plug the sensor into your computer with USB and flash it:
   ```bash
   esphome run xiao-soil-moisture-monitor.yaml
   ```
   If the sensor is asleep, the USB port will not show up. Hold the **BOOT** button on the XIAO board while you plug in the cable, then try again.
4. Home Assistant will find the new device. Add it from **Settings > Devices & services**.

The end of the MAC address is added to the device name (for example `xiao-soil-moisture-a1b2c3`), so you can flash the same file to as many sensors as you like.

### Updating over WiFi

The sensor is asleep most of the time, so it can not receive an update on its own. Press the button on the sensor to wake it up. It stays awake for about 30 seconds. Start the upload during that time.


## Using the sensor

The button and LEDs work the same as stock:

- **One press:** check the soil now. The LED shows red (dry), yellow (almost dry) or green (normal).
- **Three quick presses:** start calibration. While the red LED blinks, keep the sensor in dry soil (or air). While the green LED blinks, put it in wet soil. Fast green blinks mean the calibration worked, fast red blinks mean it failed.

See the [stock firmware readme](https://github.com/Seeed-Studio/xiao-esphome-projects/tree/main/projects/xiao-soil-moisture-monitor) for more details.

