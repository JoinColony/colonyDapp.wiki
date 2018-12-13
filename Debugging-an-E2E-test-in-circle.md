Connect to the circle instance via ssh (re-run the tests with ssh first). Open the dropdown on the top-right saying "rerun workflow" and click on "rerun job with SSH".

Then, as the tests run, click the tab below `Spin up environment`, which says `Run with SSH`. There you'll see something like:
```
You can now SSH into this box if your SSH public key is added:
    $ ssh -p 64535 18.208.151.168
```
Use those values to ssh into the machine (here's the [official guide](https://circleci.com/docs/2.0/browser-testing/#interacting-with-the-browser-over-vnc)):

```
ssh -p PORT ubuntu@IP_ADDRESS -L 5902:localhost:5901
```

Wait until tests are finished and machine is waiting, then do the following on the circle machine:

```bash
vncserver -geometry 1280x1024 -depth 24
# pick any password with > 6 chars, but you're going to need it later. No need for a read-only password
export DISPLAY=:1.0
metacity &
```


In [Chicken](https://sourceforge.net/projects/chicken/) (or your favourite VNC client): 

Connect to `localhost:5902` and type in your password from before

On the ssh terminal

* Kill any running processes (ganache, Trufflepig, etc)
* We need to export the docker environment variables again 
	* Find the step “Setup a remote Docker engine” and you’ll see all the docker environment variables used like this example: 
```
  DOCKER_CERT_PATH=/tmp/docker-certs259861881
  DOCKER_HOST=tcp://35.229.19.161:2376
  DOCKER_MACHINE_NAME=36453563
  DOCKER_TLS_VERIFY=1
  NO_PROXY=127.0.0.1,localhost,circleci-internal-outer-build-agent,35.229.19.161:2376
```

Then one, after the other do 

```
export DOCKER_CERT_PATH=/tmp/docker-certs259861881
export DOCKER_HOST=tcp://35.229.19.161:2376
...
```

Warning! Your values are probably different from these! Take your time, you’ve got two hours.

* Start the stack:

```bash
cd colonyDapp
./scripts/start_all.js & # Do NOT forget the ampersand!
```
(The ampersand is used to run in the background, wait for the message “Stack started”)

* Open cypress:
```
yarn cypress open
``` 

* Take a look at your VNC window, cypress should be open. Run your favourite tests now

Good luck! 🤞