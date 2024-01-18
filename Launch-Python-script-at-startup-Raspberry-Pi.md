Aight, as a team we have googled this way too much, so here is the definitive version. We based ourselves [this tutorial](https://www.instructables.com/Raspberry-Pi-Launch-Python-script-on-startup/). However for future reference if it's down here is the overall logic:
1. Create a shell script in the raspberry pi, call it `launcher.sh` the specific folder doesn't matter
2. Type in something akin to the following (replace with your own program path and name):
```powershell
#!/bin/sh
# launcher.sh
# Echo date and time
echo "Launching script at $(date)"

# Navigate to the script directory
cd /home/soar/NSL_23_24_PAYLOADEECS/zero_dev

# Save the current PID to a text file
echo $$ > my_zero_pid.txt

# Execute the Python script here my_zero.py is our python file
sudo -E python my_zero.py

# Change back to the home directory or any other desired location
cd /
```
3. Run `chmod 755 launcher.sh` to make it executable on linux
4. Create a folder called logs to store the logs of your program, I suggest at the root of your user folder, for instance for us it was: `cd /home/soar/ && mkdir logs`
5. Run `sudo crontab -e`, and choose your favorite editor (I personally like Vi but for beginners Nano is much better)
6. Go to the very end of the file you just opened type something akin to the following (replace it with your own launcher path):
```
@reboot sudo -E sh /home/soar/NSL_23_24_PAYLOADEECS/zero_dev/launcher.sh >/home/soar/logs/cronlog 2>&1
```
7. Save the file and exit
8. Run `sudo reboot` to test out if it worked
9. Connect back to your pi and go over this checklist to see if the automated run worked:
- [ ] CD into the logs folder you created earlier, is there a file named cronlog?
- [ ] Inspect the cronlog file, did your shell script print a date?
- [ ] do you see in the log that your python program started running?
- [ ] Do the logs report a clean run without any exceptions due to libraries?
10. If any of the above didn't go through keep reading, else: congratulations! you managed to get a python script running on a raspberry pi automatically at startup

## Handling Issues
### No cronlog file
If there is no cronlog file in your logs folder. First did you create a logs folder? If so then make sure that you put the correct path in the `crontab`, to check just type again `sudo crontab -e` go to the very end of the file and check if your path is absolutely correct for the second part of the command the one that looks like `>/home/soar/logs/cronlog 2>&1`.
If the above are correct then maybe you're just having problems with the write permissions to the logs folder, google the most up to date version of how to set permissions to a folder and assign the permissions to logs so that a sudo user can modify it

### No date
If there is a cronlog bug no date, double check your shell script path is correct, if your cronlog path was correct you must not be that far off

### No log of python program running
Check the path that you put in the `launcher.sh` script and make sure that's the path of your python file and the exact same name as your python file. Also make sure is an absolute path and not a path relative to the `launcher.sh` script

### No clean run (library missing exceptions)
So this one was a tricky one to figure out for me, but here is the gist of it: in Raspberry pi you must make sure you install python libraries that your sudo can access. If you've been just running your scripts as `python3 my_zero.py` instead of `sudo python3 my_zero.py`, then I would suggest you go one by one of the libraries you installed and install them using `sudo`, maybe this command will prove helpful for precision:
```
sudo python3 -m pip install {library name}
```
Once that is done test it by running your program as sudo, not the user. If it works then probably the automated script will now work too

## Documented By
Alvaro J Lazaro, MTFBWY