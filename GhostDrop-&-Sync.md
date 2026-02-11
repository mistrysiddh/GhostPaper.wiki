# GhostDrop & Sync 📶

GhostDrop is GhostPaper OS's built-in wireless transfer utility. it allows you to upload books directly from your phone, tablet, or computer to the device's SD card without needing to remove the card or use a USB cable.

## 🚀 How to use GhostDrop

1.  **Open Sync**: From the Dashboard or Library Menu, select **SYNC**.
2.  **Connection**: The device will attempt to connect to your configured WiFi. If successful, it will display a **QR Code**.
3.  **Scan & Access**: Scan the QR code with your smartphone or enter the displayed IP address (e.g., `http://192.168.1.50`) into your computer's browser.
4.  **Upload**: You will see a minimalist web interface. Select a `.txt` file from your local storage and hit **Upload**.
5.  **Finish**: Once you are done uploading, tap **STOP SYNC** on the LilyGo device. The system will automatically scan for new files and update your library.

## 🛠️ Technical Details
- **Protocol**: HTTP (Port 80).
- **Storage**: Files are written directly to the SD card root.
- **Requirements**: Both the LilyGo device and your uploading device must be on the same local network.
- **File Types**: Currently optimized for `.txt` files.

## 💡 Troubleshooting
- **WiFi Connection Failed**: Check your credentials in the WiFi setup menu. Ensure you are within range of a 2.4GHz network (ESP32-S3 does not support 5GHz).
- **Page Not Loading**: Ensure your phone isn't automatically switching to mobile data if it detects the local WiFi "has no internet".