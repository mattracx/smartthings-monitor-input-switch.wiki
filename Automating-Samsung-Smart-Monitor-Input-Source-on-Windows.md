# Automating Samsung Smart Monitor Input Source on Windows

If you're a Windows user looking to automate changing the input source of your Samsung Smart Monitor, you can do so using batch scripting and Microsoft PowerToys. Follow the steps below to set up automation:

## Step 1: Create a Batch Script

1. Open a text editor such as Notepad/VS Code.
2. Write a batch script to send a POST request to the SmartThings API endpoint for changing input source.
```batch
@echo off
setlocal

rem Set your SmartThings API access token
set TOKEN=YOUR_API_TOKEN_HERE

rem Set your Samsung Smart Monitor Device ID
set DEVICE_ID=YOUR_DEVICE_ID_HERE

rem Set your desired input source
set INPUT_SOURCE=YOUR_INPUT_SOURCE_NAME_HERE

rem Define the SmartThings API endpoint for changing input source
set ENDPOINT=https://api.smartthings.com/v1/devices/%DEVICE_ID%/commands

rem Construct the JSON payload
set "JSON=[{\"component\": \"main\", \"capability\": \"samsungvd.mediaInputSource\", \"command\": \"setInputSource\", \"arguments\": [\"%INPUT_SOURCE%\"]}]"

rem Send a POST request to the SmartThings API endpoint
start /min curl -X POST ^
-H "Authorization: Bearer %TOKEN%" ^
-H "Content-Type: application/json" ^
-d "%JSON%" ^
%ENDPOINT%

endlocal
```

3. Include necessary headers (e.g., Authorization with your API token) and JSON payload specifying the input source change command.
4. Save the batch script with a descriptive name (e.g., `change_input_source.bat`).

![Windows Batch Script](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/66f050af-7cc5-4988-a9b3-ef3cbbb9e171)


## Step 2: Install Microsoft PowerToys

1. Download and install [Microsoft PowerToys](https://github.com/microsoft/PowerToys/releases).
2. Open PowerToys and navigate to the Keyboard Manager.

## Step 3: Assign a Keyboard Shortcut

1. In the Keyboard Manager, click on "Remap a key."
2. Click on "Type Key" and press the desired key combination to trigger the batch script.
3. In the "Mapped To" section, select "Launch Application" and choose the batch script you created.
4. Click on "OK" to save the shortcut mapping.

![Microsoft PowerToys Keyboard Shortcuts](https://github.com/mattracx/smartthings-monitor-input-switch/assets/1215814/2f876002-62ef-498a-a16b-58aee1152f8b)


## Step 4: Test the Keyboard Shortcut

1. Press the assigned keyboard shortcut to trigger the batch script.
2. Verify that the input source of your Samsung Smart Monitor changes accordingly.

Now, you can change your monitor's input source with just a keystroke, thanks to the automation setup on your Windows system.
