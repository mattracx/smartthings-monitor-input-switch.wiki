# Creating Siri Shortcuts and Assigning Keyboard Shortcut

In this guide, we'll walk through the process of creating Siri Shortcuts on macOS and assigning a keyboard shortcut to trigger the shortcut. This will allow you to automate the process of changing your Samsung Smart Monitor's input source with just a keystroke.

## Step 1: Create a Siri Shortcut

1. Open the "Shortcuts" app on your macOS device.
2. Tap on the "+" icon to create a new shortcut.

![Shortcuts](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/c10d83f1-6863-4b9e-9eb5-18251becbaea)

3. Tap on "Add Action" to add an action to the shortcut.
4. In the search bar, type "Text" and drag it to your workflow.
   - Paste the following JSON inside:

   ```json 
   [
    {
        "component": "main",
        "capability": "samsungvd.mediaInputSource",
        "command": "setInputSource",
        "arguments": [
            "PC"
        ]
    }
   ] 

As you can see in the arguments I specified `PC`. This is the name of your Input Source that appears while normally switching source, with a remote for example. Input sources can be renamed in the Smart Monitor settings, in my case I have plugged a MacBook Air M2 through USB-C and Windows Laptop connected via HDMI, then renamed the sources into PC and Mac.
![IMG_1484](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/0b49991f-6127-44dc-9a58-203ca2092f76)

4. Now back to Siri Shortcuts, in the search bar, type "Get Contents of URL" and drag it to your workflow.
5. Configure the action with the following details:
   - Method: POST
   - URL: Your SmartThings API endpoint for changing input source.
   - Headers: Include "Authorization" as a key, in the value paste `Bearer + Your SmartThings API Token` (eg: Bearer XXXXXXXXXXXXXX).
   - Headers: Include "Content-Type" as a key, in the value paste `application/json`
   - Body: JSON payload specifying the input source change command. In request body select File, and in the File selection inject the Text Action
![Text Action](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/719a7b2f-cbf9-42a6-ae0f-e74e70f90f54)

![Shortcut Actions](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/a81c9254-aa06-4a7b-85e4-43c3483c1225)

6. Tap on the Shortcut Title button to customize the shortcut name and icon.
7. Obviously, it can also be triggered by voice, using Siri.

## Step 2: Assign a Keyboard Shortcut

1. After the shortcut is added to your Siri Shortcuts library, tap on "Keyboard Shortcut" under the "Info" tab.
2. Press the desired key combination to assign a keyboard shortcut to the Siri Shortcut. (I used `CMD ⌘ + CTRL ^ + 1/2` for switching between Mac and PC)
3. Close the "Shortcuts" app and test the keyboard shortcut to ensure it triggers the desired action.

![Keyboard Shortcut](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/ffd3cf26-64f2-4773-84e5-25a3a48617f8)


Now, whenever you press the assigned keyboard shortcut, your Siri Shortcut will be triggered, automating the process of changing your monitor's input source.
