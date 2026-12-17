Thank you for downloading UAC for Ubuntu 26.04!
Before you begin, open UAC-for-GitHub and follow the second # line's insructions, then towards the bottom, change "YOUR_ADMIN_USERNAME" to exactly your admin's Ubuntu login name, not name.
Also in file manager change the .txt to .sh. Also, type in this command to terminal cd ~/Downloads (to verify run ls and the file should appear) then use sudo mv your-script.sh /usr/local/bin/UAC for Github then type in your password (to verify run ls /usr/local/bin/ and the filename should appear). Then, run sudo chmod +x /usr/local/bin/uac-prompt (to verify run ls -l /usr/local/bin/UAC for Github and it should show r -x for everyone).
To test, run UAC for Github.sh and it will run. Also, it is wise to test on a Guest non-admin account to see it it works. Also, check if your PC has Ptyxis, if not change it to whatever the system name for Terminal is.
And again thank you!
