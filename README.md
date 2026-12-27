# CVLab embedded controllers

[Platform video](https://youtu.be/3tm7NqCpE-c)

The Arduino sketches implement the network-facing mechanisms used by CVLabCore.

| Directory | Device |
| --- | --- |
| carousel | Separate upper and lower carousel sketches |
| pHmetter | Analogue pH probe |
| pippette | Pipette accessory servos |
| plc_server | Opta PLC and relay expansion |
| polisher | Electrochemical station accessories |
| pumps | Peristaltic pumps and lift |
| stirrer | Stirring and washing |
| toledopHmetter | Toledo meter button actuator |

Use Arduino IDE with the matching UNO R4 WiFi or Opta board support. Inspect each sketch's includes for WiFiS3, WiFi, Servo, LED matrix and Opta expansion requirements. Build one target at a time. For carousels keep the selected sketch separate from the other sketch to avoid duplicate setup and loop functions.

Check board assignment, pin map, network settings and port against the installed unit before uploading. Keep local wireless configuration private. Uploading resets the controller. Coordinate commissioning with the equipment operator. The Python dummy services can exercise command formats without flashing a board.

## Software licence

The original CVLab software in this repository is licensed under the [GNU General Public License, version 3 only](LICENSE) (`GPL-3.0-only`). This grant excludes manuscript text and figures, photographs, experimental data and third-party materials. Third-party components retain their own terms.
