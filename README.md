# codespaces-vnc (2-core/Potato version)
Virtual linux computer with GitHub codespaces.

### How to run
- Fork the repo (or just create codespace using it without a fork)
- Create a new codespace from the repo
- move the file `gp-vncsession` to the bin directory using `sudo mv ./gp-vncsession /usr/bin/gp-vncsession`
- run `gp-vncsession` in the terminal
   - Wait for the program to fully finish
   - port `6080` should open which links to noVNC dashboard to access device


### Firefox
If you want to browse the web, you will need to install a browser. To install firefox, run ``sudo apt-get update && sudo apt-get install firefox``. When it's finished, you should see firefox in the application list.

### An even better use (in my opinion), WINE!
For those of you who don't know, winehq (or just wine) is a windows emulator for linux systems that is really useful for running exe apps or .NET things. Now you can easily install it via:
```bash
sudo apt-get update
sudo apt-get install wine
wine #your application's path
```

### Credits
- Created by hackermondev
- 2-core/Potato version by me, TMFR (TooManyFactoryResets)
