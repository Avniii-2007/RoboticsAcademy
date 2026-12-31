### [Back to main README.](../README.md)

# Troubleshooting Robotics Academy

## Docker does not launch

If the Robotics Academy Docker container does not launch properly and shows an error saying it could not connect to the database, **only restart the Robotics Academy container**, not the database container that was launched separately via `docker compose`.

---

## PostgreSQL Port Conflict When Starting Database Container

### Issue

When following the [official installation instructions](https://jderobot.github.io/RoboticsAcademy/user_guide/#installation) to set up the Robotics Academy environment using Docker, you might encounter an error when launching the PostgreSQL container:

```bash
Error starting userland proxy: listen tcp4 0.0.0.0:5432: bind: address already in use
```

This usually occurs because port 5432 is already in use, commonly by a locally installed PostgreSQL service.

### Example Scenario

Suppose you successfully start the PostgreSQL Docker container once. Later, after stopping the container and rebooting your machine, your system's local PostgreSQL service might start automatically and occupy port 5432. If you then try to restart the container, Docker will fail to bind to the port.

## Solution – Free Port 5432 on Linux

Before making changes, check whether PostgreSQL is currently running and enabled on boot so you can restore the same state later:

```bash
systemctl is-active postgresql
systemctl is-enabled postgresql
```

### Option 1: Stop PostgreSQL for this session only

If you only want to free port 5432 for now (it will still start at the next boot if it was already enabled):

```bash
sudo systemctl stop postgresql
```

### Option 2: Disable PostgreSQL at boot (persistent)

If you do not want local PostgreSQL to start automatically on future reboots:

```bash
sudo systemctl stop postgresql
sudo systemctl disable postgresql
```

After freeing port 5432, follow the [official installation instructions](https://jderobot.github.io/RoboticsAcademy/user_guide/#installation).

### Restoring Local PostgreSQL Later

Once you have stopped the Robotics Academy database container and released port 5432:

- If PostgreSQL was previously running (`active`), start it again:

```bash
sudo systemctl start postgresql
```

- Only if you ran `sudo systemctl disable postgresql` **and** `systemctl is-enabled postgresql` previously reported `enabled`, re-enable it on boot:

```bash
sudo systemctl enable postgresql
```

If `systemctl is-enabled postgresql` originally reported `disabled`, leave it disabled instead of running `enable`.
