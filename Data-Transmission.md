# Network Architecture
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

 5. After successfully registering the end device, you can edit the Arduino sketch to authenticate the device with the credentials generated in step 4. The sketch can be found in the **sketches/lorawan_send** folder, which contains two files: **LoRaWAN_Script.ino** and **config.h**. The config file includes the required attributes for authentication, such as **AppKey** and **DevEUI**. You can copy the credentials of your end device and paste them into the script. _(Hint: in the copy section, there is a button on the left to convert the values into the required hexadecimal format.)_

# LoRaWAN - End Device Configuration

# BLE - Server Configuration

# BLE - Client Configuration
