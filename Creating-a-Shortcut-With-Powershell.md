To create a PowerShell script that has an icon and runs when clicked, you can follow these steps:

1. **Save your PowerShell script with a .ps1 extension.**

2. **Create a shortcut to the script:**
   - Right-click on your desktop or in the folder where you want the shortcut to be.
   - Select `New` -> `Shortcut`.
   - For the location of the item, enter the path to your PowerShell script, e.g., `C:\Path\To\YourScript.ps1`.
   - Click `Next` and give your shortcut a name.
   - Click `Finish`.

3. **Assign an icon to the shortcut:**
   - Right-click on the shortcut you created and select `Properties`.
   - In the `Shortcut` tab, click on `Change Icon`.
   - Browse and select an icon file (.ico) you want to use.
   - Click `OK`, then `Apply`, and `OK` again.

4. **Set the shortcut to run the script with PowerShell:**
   - In the same `Properties` window, in the `Target` field, prepend `powershell.exe -File ` to the path of your script.
     - For example, change `C:\Path\To\YourScript.ps1` to `powershell.exe -File C:\Path\To\YourScript.ps1`.
   - Ensure that the `Start in` field is set to the directory where your script is located.

Here’s a step-by-step guide:

1. **Save your PowerShell script:** Let's assume your script is saved as `C:\Scripts\MyScript.ps1`.

2. **Create a shortcut:**
   - Right-click on the desktop or inside the folder where you want the shortcut.
   - Select `New` -> `Shortcut`.
   - In the location field, enter `powershell.exe -File "C:\Scripts\MyScript.ps1"`.
   - Click `Next` and name your shortcut (e.g., `My PowerShell Script`).
   - Click `Finish`.

3. **Assign an icon:**
   - Right-click on the newly created shortcut and select `Properties`.
   - Go to the `Shortcut` tab and click `Change Icon`.
   - Browse to find an .ico file or select from the default icons.
   - Select the icon you want to use and click `OK`.
   - Click `Apply` and then `OK`.

Now, when you double-click the shortcut, your PowerShell script will run, and it will have the icon you selected.

### Optional: Setting Execution Policy

Depending on your system's execution policy, you might need to adjust it to allow running scripts:

1. Open PowerShell as an administrator.
2. Run the following command to set the execution policy:
   ```powershell
   Set-ExecutionPolicy RemoteSigned
   ```
3. Confirm the change if prompted.

This policy change allows running scripts that are downloaded from the internet if they are signed by a trusted publisher while allowing local scripts to run without a signature. Adjust the policy as needed based on your security requirements.