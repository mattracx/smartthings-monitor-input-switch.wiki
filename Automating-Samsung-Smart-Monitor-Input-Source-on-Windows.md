# Automating Samsung Smart Monitor Input Source on Windows

If you're a Windows user looking to automate changing the input source of your Samsung Smart Monitor, you can do so using batch scripting and Microsoft PowerToys. Follow the steps below to set up automation:

## Step 1: Create a Batch Script

1. Open a text editor such as Notepad/VS Code.
2. Write a batch script to send a POST request to the SmartThings API endpoint for changing input source.
3. Include necessary headers (e.g., Authorization with your API token) and JSON payload specifying the input source change command.
4. Save the batch script with a descriptive name (e.g., `change_input_source.bat`).

## Step 2: Install Microsoft PowerToys

1. Download and install [Microsoft PowerToys](https://github.com/microsoft/PowerToys/releases).
2. Open PowerToys and navigate to the Keyboard Manager.

## Step 3: Assign a Keyboard Shortcut

1. In the Keyboard Manager, click on "Remap a key."
2. Click on "Type Key" and press the desired key combination to trigger the batch script.
3. In the "Mapped To" section, select "Launch Application" and choose the batch script you created.
4. Click on "OK" to save the shortcut mapping.

## Step 4: Test the Keyboard Shortcut

1. Press the assigned keyboard shortcut to trigger the batch script.
2. Verify that the input source of your Samsung Smart Monitor changes accordingly.

Now, you can change your monitor's input source with just a keystroke, thanks to the automation setup on your Windows system.
