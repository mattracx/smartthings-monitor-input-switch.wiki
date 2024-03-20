# Siri Shortcut Template for Samsung Smart Monitor Input Source

If you're a Samsung Smart Monitor user looking for a quick and easy way to change input sources with Siri Shortcuts, you're in luck! This template provides a ready-to-use Siri Shortcut that you can customize with your device ID, API token, and desired input source.

## Template

### Siri Shortcut Name: Change Monitor Input

#### Shortcut Details:

- **Action:** Make a Web Request
- **Method:** POST
- **URL:** Your SmartThings API endpoint for changing input source.
- **Headers:**
  - **Authorization:** Bearer YOUR_API_TOKEN
  - **Content-Type:** application/json
- **Body:** JSON payload specifying the input source change command.

#### Customizable Parameters:

- **Device ID:** Replace `YOUR_DEVICE_ID` with the ID of your Samsung Smart Monitor, which can be retrieved by following [this guide](https://github.com/mattracx/smartthings-monitor-input-switch/wiki/Retrieving-Samsung-Device-ID-from-SmartThings-Website).
- **API Token:** Replace `YOUR_API_TOKEN` with your SmartThings API access token, which can be retrieved by following [this guide](https://github.com/mattracx/smartthings-monitor-input-switch/wiki/Obtaining-a-Samsung-SmartThings-API-Token).
- **Input Source:** Replace `"YOUR_INPUT_SOURCE_NAME"` with your desired input source (e.g., `"HDMI"`).

**Please note that Input Sources name can be changed through the monitor settings via Remote.**

#### Example JSON Body:

```json
[
    {
        "component": "main",
        "capability": "samsungvd.mediaInputSource",
        "command": "setInputSource",
        "arguments": [
            "YOUR_INPUT_SOURCE_NAME"
        ]
    }
]
```

![Siri Shortcut Template](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/308b44ac-a2b7-4954-9da0-c32c353c9005)

## Usage

Just click the button below to add the Template to your Shortcuts Library

[![Change Monitor Input - Siri Shortcut Template](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/b7260abb-c3c9-457b-8926-1a8f8983860b)](https://www.icloud.com/shortcuts/13a073878eb44b3fb6a24240524366bb)

**After adding to your Shortcuts library, the shortcut can be customized according to your needs** and can be triggered by voice with Siri, keyboard shortcut,  Watch or any other method supported by the Shortcuts app.

Now, you can change your Samsung Smart Monitor's input source with ease, thanks to this convenient Siri Shortcut template!