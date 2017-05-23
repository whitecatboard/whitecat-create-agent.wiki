# Ubuntu update

1. Open a terminal and kill the agent

   ```lua
   sudo killall wccagent
   ```

1. Download the installer

   [http://downloads.whitecatboard.org/agent/createagent-linux-x64.run](http://downloads.whitecatboard.org/agent/createagent-linux-x64.run)

1. Unzip

   If you download the installer in Google Chrome, a toolbar is displayed at the bottom of the screen listing the file. For now, the installer is not signed, so you will receive a warning.

   ![](http://git.whitecatboard.org/linux-install-0.png)

   Click Keep for finish the download.

1. Run the installer

   Open a terminal, and go to the Downloads folder:

   ```lua
   cd Downloads
   ```

   Assign execution rights to the createagent-linux-x64.run file and run with sudo:

   ```lua
   chmod +x createagent-linux-x64.run
   sudo ./createagent-linux-x64.run
   ```   

1. Forward, Forward, and Finish

   Click Forward:

   ![](http://git.whitecatboard.org/linux-install-1.png)

   Click Forward:

   ![](http://git.whitecatboard.org/linux-install-2.png)

   Click Finish:

   ![](http://git.whitecatboard.org/linux-install-3.png)

1. Run The White Create Agent

   On Linux, the agent is not started when the installer finish. For start the agent manually click the Whitecat's shortcut in your desktop. 

   ![](http://git.whitecatboard.org/linux-install-4.png)

   In the system try, the Whitecat's icon appears, indicating that the agent is running:

   ![](http://git.whitecatboard.org/linux-install-5.png)

   Don't worry about that, in the next computer's boot the agent will be started automatically.

1. Open The Whitecat IDE and start to create [ESP32](https://espressif.com/en/products/hardware/esp32/overview) applications for Lua RTOS devices in an easy way.

   [https://ide.whitecatboard.org](https://ide.whitecatboard.org)