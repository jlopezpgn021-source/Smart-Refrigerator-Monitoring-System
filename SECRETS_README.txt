WHAT TO DO WITH secrets.h (main board only)

secrets.h holds the Wi-Fi and Firebase logins for the main board. The
main board won't compile without it. The fridge screen and System 2
don't need it.

1. Unzip main_terminal.zip. You get a folder called main_terminal.
2. Put secrets.h inside that folder, next to main_terminal.ino:
     main_terminal/
       main_terminal.ino
       secrets.h            <- here
       secrets.example.h
3. Keep the name exactly "secrets.h" (not secrets.h.txt). On Windows,
   turn on View > Show > File name extensions to check.
4. Open main_terminal.ino in Arduino IDE. secrets.h shows up as a tab
   at the top. Don't change it unless the Wi-Fi changes.
5. Upload as in HOW_TO_FLASH.txt (ESP32S3 Dev Module, OPI PSRAM,
   Huge APP).

If the Wi-Fi network is different where you are:
- Change SECRET_WIFI_SSID and SECRET_WIFI_PASSWORD to that network.
  Use a 2.4 GHz network (the ESP32 can't join 5 GHz).
- The fridge screen must be on the same Wi-Fi, or System 2's readings
  won't reach it.
- Leave everything else in the file as it is.

Keep it private:
- Don't upload secrets.h to GitHub or post it in a group chat.
- The repo already ignores it, so "git add ." won't pick it up.
