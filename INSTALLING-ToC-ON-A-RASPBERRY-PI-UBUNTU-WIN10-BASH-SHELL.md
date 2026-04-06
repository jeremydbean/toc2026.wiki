# Installing ToC on Raspberry Pi / Ubuntu / Windows 10 Bash

> **Note:** For modern deployments, see [Deploying ToC](Deploying-ToC) which covers Docker (recommended). This page covers the legacy native install process for Ubuntu/Raspberry Pi.

---

## Pre-Install Requirements

Open a terminal and run:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install build-essential telnet git lnav libcurl4-openssl-dev
```

> Ubuntu 18.04 LTS is recommended for native builds. For newer Ubuntu versions, use Docker — see [Deploying ToC](Deploying-ToC).

---

## Cloning the Repository

```bash
cd ~
git clone https://github.com/jeremydbean/toc2026.git toc
cd toc
```

---

## Building and Starting the MUD

```bash
# Set permissions (replace 'toc' with your username if different)
sudo chown -R toc:toc ~/toc
sudo chmod -R 755 ~/toc

# Build
cd src
make
cp merc ../area

# Run
cd ../area
./merc 9000 &
```

> **Important:** Include the `&` so the process runs in the background. If the MUD still dies when you log off, use `nohup ./merc 9000 &`.

---

## Testing

In a new terminal:

```bash
telnet localhost 9000
```

---

## Logging Output

To view the log in real time AND save it to a file:

```bash
cd area
./merc 9000 2>&1 | tee -a ../log/logfile_$(date '+%Y-%m-%d-%H').txt
```

---

## Making the MUD Start Automatically

Add to `~/.bashrc` to change into the area directory automatically on login:

```bash
echo 'cd /home/toc/area' >> ~/.bashrc
source ~/.bashrc
```

---

## Stopping the MUD

```bash
# Find the process ID
ps ux | grep merc

# Kill it (replace 1652 with the actual PID)
kill 1652
```

---

## Automatic Restart with Monit

Monit will restart the MUD if it crashes or stops listening on port 9000.

```bash
sudo apt-get install monit
sudo nano /etc/monit/conf.d/merc
```

Paste:

```
check host localhost with address 127.0.0.1
  start program = "/bin/bash -c '/home/toc/startup.sh'"
  stop program  = "/bin/bash -c '/home/toc/toc_kill.sh'"
  if failed port 9000 then exec "/bin/bash -c '/home/toc/startup.sh'"
```

Then apply:

```bash
sudo monit reload
sudo monit validate
```

---

## Updating from GitHub

```bash
cd ~/toc
git pull
cd src && make
cp merc ../area
# Restart the MUD
```

---

## Pushing Changes Back to GitHub

```bash
git add -A
git commit -m "describe your changes"
git push
```

You'll need a [GitHub personal access token](https://github.com/settings/tokens) when prompted for a password.
