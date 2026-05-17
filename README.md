# ESP32 + nRF24L01+PA+LNA

This is a small, ready-to-use ESP32 example for sending a simple `hello` message with two nRF24L01+PA+LNA radio modules.

One ESP32 is the transmitter. It sends `hello` once every second. The other ESP32 is the receiver. It prints the message in Serial Monitor. Auto ACK is enabled, so the transmitter also tells you if the receiver answered or not.

The setup is kept simple on purpose. It uses stable RF24 settings that are usually easier to get working with the long-range PA+LNA modules.

## What you need

- 2 ESP32 boards
- 2 nRF24L01+PA+LNA modules
- 2 antennas for the radio modules
- Jumper wires
- A good 3.3V power source for each radio module
- A capacitor for each radio module, usually `10uF` to `100uF`
- Arduino IDE or another Arduino-compatible editor
- The RF24 library by TMRh20

## Files in this repo

| File | Use it for |
| --- | --- |
| `ESP32_nRF24_TX.txt` | Upload this code to the ESP32 that sends data |
| `ESP32_nRF24_RX.txt` | Upload this code to the ESP32 that receives data |
| `README.md` | Wiring, setup, and troubleshooting guide |

The code files are saved as `.txt` so they are easy to open and copy. If your editor needs Arduino sketch files, copy each file into its own `.ino` sketch.

## Wiring

Use the same wiring on both ESP32 boards.

| nRF24L01+PA+LNA pin | ESP32 pin |
| --- | --- |
| GND | GND |
| VCC | 3V3 |
| CE | GPIO16 |
| CSN / CS | GPIO5 |
| SCK | GPIO18 |
| MOSI | GPIO23 |
| MISO | GPIO19 |
| IRQ | Not connected |

Please do not connect VCC to 5V. These modules are 3.3V modules.

## Power notes that really matter

Most problems with nRF24L01+PA+LNA modules are power problems, not code problems.

A normal ESP32 3.3V pin may work for some boards, but it can also be too weak for PA+LNA modules, especially when the radio starts transmitting. If the module is not getting clean power, you may see failed ACKs, random disconnects, or `RF24 init failed` in Serial Monitor.

For a more stable setup:

- Use a separate 3.3V regulator if you can.
- Put a `10uF` to `100uF` capacitor between VCC and GND near the radio module.
- Keep the radio wires short.
- Make sure both ESP32 boards and radio modules share GND.
- Start with low power settings first, then increase the power later if needed.

The example uses `RF24_PA_MIN` to avoid power drops while you are testing. After everything works, you can try `RF24_PA_LOW`, `RF24_PA_HIGH`, or `RF24_PA_MAX`, but only if your power supply is good enough.

## Arduino IDE setup

1. Install ESP32 board support in Arduino IDE.
2. Install the `RF24` library by TMRh20 from Library Manager.
3. Open the transmitter code from `ESP32_nRF24_TX.txt`.
4. Copy it into a new Arduino sketch.
5. Select your ESP32 board and port.
6. Upload it to the first ESP32.
7. Open the receiver code from `ESP32_nRF24_RX.txt`.
8. Copy it into another Arduino sketch.
9. Upload it to the second ESP32.
10. Open Serial Monitor for both boards at `115200` baud.

## How to run it

1. Power both ESP32 boards.
2. Keep the radios close for the first test, around 1 to 2 meters apart.
3. Open the receiver Serial Monitor first.
4. You should see a message like this:

```text
RX ready. Waiting for data...
```

5. Open the transmitter Serial Monitor.
6. You should see messages like this:

```text
TX ready. Sending 'hello' every 1s...
Send OK (ACK received)
```

7. On the receiver side, you should see:

```text
Pipe 0, len 5: hello
```

If the transmitter prints `Send FAILED (no ACK)`, check the troubleshooting section below.

## Radio settings used here

Both sketches must use the same radio settings.

| Setting | Value |
| --- | --- |
| Channel | `76` |
| Data rate | `RF24_250KBPS` |
| PA level | `RF24_PA_MIN` |
| CRC | `RF24_CRC_16` |
| Address width | `5` bytes |
| Pipe address | `1Node` |
| Payload size | `5` bytes |
| Auto ACK | Enabled |
| Dynamic payloads | Disabled |

The payload size is fixed to 5 bytes because the transmitter sends `hello`. If you send a longer or shorter message, change the payload size and the read/write length in both files.

## Changing the message

In the transmitter file, change this line:

```cpp
const char message[] = "hello";
```

If your new message has a different length, update these values in both transmitter and receiver code:

```cpp
radio.setPayloadSize(5);
radio.write(message, 5);
radio.read(&buffer, 5);
```

For example, if you send `test`, use payload size `4`, write length `4`, and read length `4`. Also make the receiver buffer large enough for the text plus the ending zero byte.

## Using different pins

If you want to use different CE or CSN pins, change these two lines in both files:

```cpp
static const uint8_t PIN_CE = 16;
static const uint8_t PIN_CSN = 5;
```

If you want to use different SPI pins, change this line in both files:

```cpp
SPI.begin(18, 19, 23, PIN_CSN);
```

The order is:

```text
SCK, MISO, MOSI, SS
```

## Troubleshooting

### `RF24 init failed. Check wiring and power.`

Check these first:

- VCC is connected to 3.3V, not 5V.
- GND is connected.
- CE, CSN, SCK, MOSI, and MISO are wired to the right pins.
- The radio module has enough power.
- A capacitor is installed near VCC and GND on the radio module.
- The antenna is attached.

### Transmitter says `Send FAILED (no ACK)`

This usually means the receiver did not answer.

Try this:

- Make sure the receiver sketch is running.
- Open the receiver Serial Monitor and check that it says it is ready.
- Check that both sketches use the same channel, address, payload size, and data rate.
- Keep both modules close for testing.
- Use short wires.
- Add or replace the capacitor near the radio.
- Try another 3.3V power source.

### Messages work only sometimes

This is usually noise, weak power, or bad wiring.

Try this:

- Keep the wires shorter.
- Move away from USB 3.0 hubs, routers, and other noisy electronics.
- Try another channel, like `90`, `100`, or `110`.
- Keep `RF24_250KBPS` for better range.
- Do not use high PA power until the power supply is stable.

### Range is too short

Try this after the basic test is working:

- Put the modules higher and away from metal objects.
- Keep the antennas attached and pointed in a sensible direction.
- Use a better 3.3V regulator.
- Increase PA level step by step.
- Test outdoors or in a clear area.

## Quick checklist

Before blaming the code, check this list:

- Both modules use the same wiring.
- Both modules use 3.3V power.
- Both modules have a capacitor near VCC and GND.
- Both sketches use the same address: `1Node`.
- Both sketches use the same channel: `76`.
- Both sketches use the same payload size: `5`.
- Serial Monitor is set to `115200` baud.
- The receiver is running before testing the transmitter.

## License

This project uses the license in the `LICENSE` file.
