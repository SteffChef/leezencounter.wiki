# Network Architecture
<img width="1000" height="501" alt="image" src="https://github.com/user-attachments/assets/a42ecdbc-8d78-4bb4-b2fa-71998894a929" />

We use multiple network protocols in this project:  

* **LoRaWAN** (via The Things Network) is used as the Wide Area Network (WAN) protocol because it offers long-range coverage and low-power, machine-to-machine (M2M) communication.  
* **The Things Network** is used as the LoRaWAN provider because it offers a robust, reliable, and wide network across the EU.
* **BLE (Bluetooth Low Energy)** is used as the Personal Area Network (PAN) protocol. We use two MCUs: one analyzes and extracts bicycles from the captured photos, and the other sends the data to the TTN LoRaWAN server.
* **Application Server** is a self-hosted full-stack Next.js application with a PostgreSQL database. It serves content to end users, including features such as parking spot booking and a dashboard that displays the occupancy of the Leezenboxes.

# LoRaWAN - The Things Network Setup
1.  Register on the TTN Console: [https://console.cloud.thethings.network/](https://console.cloud.thethings.network/)

2. Create a new application (e.g., _leezencounter_): [https://eu1.cloud.thethings.network/console/applications/add](https://eu1.cloud.thethings.network/console/applications/add)
<img width="572" height="519" alt="Pasted image 20250923105946" src="https://github.com/user-attachments/assets/e2635486-f187-4e00-b6f6-5905bbb7031f" />

3. In the portal, go to the **“End Devices”** section and register a new end device.
<img width="557" height="512" alt="Pasted image 20250923110333" src="https://github.com/user-attachments/assets/3205127f-3c39-4761-9a61-1627ae25c281" />

- For **Input Method**, select **“Enter end device specifics manually.”**
        
- Set the **Frequency Plan** to **Europe 863–870 (SF12 for RX2)**.
        
- Set the **LoRaWAN Version** to **LoRaWAN Specification 1.0.0**.
        
- Set the **Regional Parameters Version** to **TS001 Technical Specification 1.0.0**.

4. For **JoinEUI**, you can enter 0000000000000000. Then, provide a **Device ID** and generate the authentication keys. Once completed, click **Register End Device**.
<img width="570" height="358" alt="Pasted image 20250923110819" src="https://github.com/user-attachments/assets/989321cd-425f-406d-b8bb-eafffb2d39f8" />

# LoRaWAN - End Device Configuration

After successfully registering the end device, you can edit the Arduino sketch to authenticate the device with the credentials generated in step 4. The sketch can be found in the **sketches/lorawan_send** folder, which contains two files: **LoRaWAN_Script.ino** and **config.h**. The config file includes the required attributes for authentication, such as **AppKey** and **DevEUI**. You can copy the credentials of your end device and paste them into the script. _(Hint: in the copy section, there is a button on the left to convert the values into the required hexadecimal format.)_

From a hardware perspective, we connected the Wio-SX1262 LoRa kit to the XIAO ESP32S3 by soldering. This creates a single unit and enables data transmission from the ESP32S3 through the Wio-SX1262 module via wired connections.  

Alternatively, an expansion board can be used.  
Example implementation: [Configuring Wio-SX1262 with XIAO ESP32S3 Kit as a LoRaWAN Sensor Node](https://youtu.be/7NptcHkVcpk?feature=shared)

# BLE - Server & Client Configuration
Bluetooth Low Energy (BLE) is an M2M protocol. Thanks to its low energy consumption, it can transmit small payloads efficiently within a Personal Area Network (PAN). BLE uses a server–client architecture (sometimes referred to as master–slave). In this model, the server provides data and services, while the client connects to the server to send and receive data.

# TTN - Uplink Formatter Configuration

In our project, IoT devices send image analysis results as JSON over raw bytes. For example, a typical payload looks like:

```json
{
  "device_id": "dev01",
  "location": "Warehouse A",
  "confidence_threshold": 0.7,
  "timestamp": "2025-09-29T16:00:00Z",
  "total_detected": 3,
  "predictions": [
    {"label": "person", "confidence": 0.95},
    {"label": "box", "confidence": 0.80},
    {"label": "forklift", "confidence": 0.78}
  ]
}
```

Without a decoder:
* The payload appears as unreadable bytes.
* JSON cannot be directly interpreted or used.
* Analytics, dashboards, and AI processing cannot consume the data.

Configuring an uplink decoder ensures that:
* Raw bytes are automatically converted into structured JSON data.
* Device information, detection results, and predictions are readable and usable.
* Data can be easily integrated into analytics, dashboards, alerts, or AI pipelines.

To add a custom decoder:

Go to your The Things Network console (e.g., The Things Network).
Navigate to your project → Payload Formatters.
Select Uplink → Custom Javascript Formatter and paste the decodeUplink function.

```javascript
function decodeUplink(input) {
  let data = {};
  try {
    // Convert raw byte array to string
    let jsonString = String.fromCharCode.apply(null, input.bytes);
    // Parse JSON
    data = JSON.parse(jsonString);
  } catch (err) {
    return {
      errors: ["Invalid JSON payload", err.toString()]
    };
  }
  return {
    data: {
      device_id: data.device_id,           // Unique device ID
      location: data.location,             // Device location
      confidence_threshold: data.confidence_threshold, // Detection threshold
      timestamp: data.timestamp,           // Event timestamp
      total_detected: data.total_detected, // Total objects detected
      predictions: data.predictions        // Array of detected objects
    }
  };
}
```

# BLE - Workaround Explanation

The BLE client runs under ESP-IDF. In theory, it should be possible to run all the components (i.e., model inference, connection to LoRa module, data transmission via LoRaWAN) on a single MCU. However, in practice this is a tough task as several technical challenges occurred when trying to implement this single-chip solution. In the following, we explain our implementation approaches and problems we faced.

At the time of implementing our solution, ESP-IDF did not provide an out-of-the-box solution for running LoRaWAN sending instructions for the XIAO ESP32-S3 together with the SX126x LoRa module family. Deprecated packages exist for other chipsets. For instance, [ttn-esp32](https://github.com/manuelbl/ttn-esp32) provides a non-Arduino implementation for sending messages via LoRaWAN for the SX127x LoRa module family (SX127x is the predecessor of SX126x and, thus, an older generation). We tried to transfer this package to the SX126x but the two chip series are fundamentally different as they come with different GPIO and SPI configurations and other hardware settings. Thus, running this component in ESP-IDF for our LoRa module did not work.

During our project, we evaluated the LoRaWAN sending capabilities of the ESP32-S3 and Wio-SX1262 by implementing a sending sketch in Arduino. The implementation of a sending sketch in Arduino for our hardwares is a straight-forward task as several guides and code examples exists in the web. However, each implementation example uses the RadioLib Arduino package, which incorporates hardware abstraction layers (HALs) for a series of LoRa modules (including the SX126x family). HALs guide the SPI transactions or GPIO operations for different hardwares and allow using the same sending script although technical differences exist between chipsets. Thus, we tried to migrate the Arduino implementation to ESP-IDF as RadioLib seems to be a core technology for LoRaWAN data transmissions.

Running RadioLib outside of Arduino but inside ESP-IDF turned out to be a challenge. For non-Arduino builds (like ESP-IDF), components can be used in IDF projects to enhance the program's capabilities. For ESP-IDF, an [ESP-IDF RadioLib component](https://components.espressif.com/components/jgromes/radiolib/versions/7.2.1?language=en) exists in the Espressif Regristy. According to the [corresponding GitHub documentation](https://github.com/jgromes/RadioLib), our LoRa module was supported as well and examples were provided showing the implementation on ESP32 chips. However, at the time implementing this solution, non-Arduino implementation examples for this RadioLib ESP-IDF component did not exist for our hardware (cf. [ESP-IDF examples folder](https://github.com/jgromes/RadioLib/tree/master/examples/NonArduino/ESP-IDF)) and required a custom HAL implementation. Implementing a HAL is a tough task and requires in-depth knowledge of the hardware. As no other open source implementation of a HAL for our use case existed back then and after many failed implementation attempts, we rejected this approach and searched for an alternative.

ESP-IDF allows to load the Arduino core a component, which gets deployed on the chip as well and allows utilizing Arduino libraries such as RadioLib. Our idea was to use the RadioLib library from the Arduino core, which includes the working HAL for our hardware. Adding the Arduino core as a component and building the project with ESP-IDF is a straight-forward task by following the [official documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/esp-idf_component.html). However, after building the project and flashing it to the device, the ESP32-S3 was not able to connect to the LoRa module. We suspect that the GPIO configurations and SPI operations were not mapped correctly by the software. After intense research and the help of the Espressif community, we noticed that projects in ESP-IDF are built differently than in Arduino. Arduino sets different settings and macros in its `sdkconfig`. We received the hint of some Espressif community members that the Arduino build configurations can be transferred to the ESP-IDF environment. One can achieve this by copying the `sdkconfig` from Arduino to the ESP-IDF environment. Under macOS, the Arduino `sdkconfig` lies under `~/Library/Arduino15/packages/esp32/tools/esp32-arduino-libs/idf-release_v5.5-b66b5448-v1/esp32s3/` (one has to install the official esp32s3 board extension in the Arduino IDE first to see this config file). After copying the settings and macros to the `sdkconfig.defaults.esp32s3` file in the ESP-IDF project, the Arduino core autostart feature has to be disabled (see the [official Espressif guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/esp-idf_component.html#configuration) how to do this). Copying the `sdkconfig` from Arduino to ESP-IDF overwrites the ESP-IDF-specific PSRAM and Flash mode settings. After building the project and flashing it to the device, the program crashes immediately, showing errors related to memory management. The following two GitHub issues address these problems and show hot to fix them, in case you encounter similar issues:  
1) https://github.com/espressif/esp-idf/issues/6288#issuecomment-1468725900
2) https://github.com/HomeSpan/HomeSpan/discussions/490

After implementing these fixes, the program did not crash anymore but the ESP32-S3 wasn't able to connect to the LoRa module. We suspect that external Arduino libraries like RadioLib were not tested with the Arduino core for ESP-IDF projects and, thus, may not work the same way as under (full) Arduino. A full list of external Arduino libraries that were tested for the Arduino core component can be found [here](https://github.com/espressif/arduino-esp32/blob/gh-pages/LIBRARIES_TEST.md). As RadioLib is not listed there, this supports our assumption.

Other approaches and repositories we tried without success:
- https://github.com/sukesh-ak/Arduino-Library-with-IDF
- https://github.com/nopnop2002/esp-idf-sx126x
- https://github.com/TobleMiner/lmic-esp-idf
- https://github.com/Inteform/esp32-lora-library
- https://github.com/rgot-org/EzLoRaWAN/tree/main
- https://github.com/ropg/LoRaWAN_ESP32

Funnily enough, this seems to be a well-known problem in the Espressif community: https://esp32.com/viewtopic.php?t=21431

The BLE approach seemed to be easier to implement as official guides from Espressif exist how to do this for two ESP32-S3 devices, which is why we started implementing this approach as a second alternative. However, this approach also has some nice side effects: multiple BLE client MCUs can we deployed, which run the compressed YOLO model and send their individual predictions to one central MCU serves as the BLE server. Thus, multiple BLE client MCUs can be deployed across a public area and results can be send to a single BLE server. This allows full utilization coverage of entire public spaces. In contrast, relying on a single MCU running all components might also require multiple MCUs to cover the same public space and capture the utilization coverage, which requires as much LoRa modules and corresponding TTN configurations as MCUs are needed to capture the public space.

