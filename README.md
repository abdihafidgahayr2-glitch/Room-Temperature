# Room Temperature & Humidity Monitor

**Student:** Abdihafid Gahayr · **Module:** IoT (Software Development, DkIT) · **I-CA 2026-27**

**Live site:** https://roommonitor-hafid.xyz
**Repository:** https://github.com/abdihafidgahayr2-glitch/Room-Temperature

## What it does

A DHT22 sensor on a Raspberry Pi reads the temperature and humidity of a room. Each reading is published over **MQTT** to a broker on an AWS EC2 server. The **FastAPI** server subscribes, saves every reading in a **PostgreSQL** database, and shows them on a login-protected dashboard with the current reading and a 24-hour graph.

If the room gets too warm, the server publishes a command over MQTT and a **servo opens the window**. When the room cools down, it closes again. The user can also open/close the window by hand and change the thresholds from the dashboard.

## How it works

1. The Pi reads the DHT22 every 30 s and publishes `{"temperature": 24.1, "humidity": 48}` to `room1/readings`.
2. The FastAPI server (subscribed to `room1/readings`) saves the reading to PostgreSQL.
3. The server checks the thresholds: temperature ≥ 25 °C and window closed → publish `{"window": "open"}` to `room1/window/cmd`; ≤ 23 °C and window open → `close`. Using two thresholds stops the window flapping.
4. The Pi (subscribed to `room1/window/cmd`) moves the servo, then publishes the real state to `room1/window/state`.
5. A logged-in user sees the live values, window state and history graph at **https://roommonitor-hafid.xyz**.

See [docs/architecture.md](docs/architecture.md) for the diagram.

## Hardware

| Part | Connection |
|---|---|
| Raspberry Pi 4 Model B | Runs `pi/room_sensor.py` |
| DFRobot DHT22 (AM2302) V2 module | + → 3.3 V (pin 1), DATA → GPIO4 (pin 7), − → GND (pin 6). The module has a built-in pull-up resistor. |
| SG90 servo ("window") | Red → 5 V (pin 2), brown → GND (pin 9), signal → GPIO18 (pin 12) |

![Wiring diagram](docs/wiring-diagram.png)

**Note:** this is a wiring diagram drawn as an image (`docs/wiring-diagram.svg`), not a Fritzing file. More notes in [docs/hardware.md](docs/hardware.md).

## Tech stack

| Layer | Technology |
|---|---|
| IoT device | Raspberry Pi, Python, `adafruit-circuitpython-dht`, `gpiozero`, `paho-mqtt` |
| Pub-sub | Mosquitto MQTT broker on EC2, TLS on port 8883 |
| Backend | FastAPI, SQLAlchemy, paho-mqtt |
| Frontend | Jinja2 templates, Bootstrap 5, Chart.js |
| Database | PostgreSQL (on the EC2 instance, localhost only) |
| Web server | Nginx reverse proxy with a Let's Encrypt HTTPS certificate |
| Cloud | AWS EC2 t3.micro (Ubuntu 26.04 LTS, eu-north-1), encrypted EBS volume, Elastic IP, custom domain `roommonitor-hafid.xyz` (Porkbun) |

## Security

**In transit**
- Browser ↔ Nginx: HTTPS only (HTTP redirects to HTTPS, HSTS header).
- Pi ↔ broker and server ↔ broker: MQTT over **TLS on 8883**. Plain port 1883 is not opened.
- Nginx ↔ FastAPI and FastAPI ↔ PostgreSQL stay on `localhost` and never leave the server.

**At rest**
- The EC2 root volume (EBS) is **encrypted** (AWS KMS), so the database files on disk are encrypted.
- User passwords are stored as **bcrypt hashes**, never in plain text.

**Access control**
- **Webserver:** every page and API endpoint requires login (session cookie: `HttpOnly`, `Secure`, `SameSite=Strict`). There is no public sign-up page; users are created with `create_user.py`. FastAPI's `/docs` is turned off.
- **MQTT channels:** anonymous access is disabled. The `server` and `pi` users each have their own password, and **ACLs** limit what each can do. Only the server can publish window commands, and only the Pi can publish readings.
- **Database:** PostgreSQL only listens on localhost and uses a dedicated `roomapp` user with a random password (not the default `postgres` user).
- **Server:** the AWS security group and the UFW firewall only allow ports 22, 80, 443 and 8883. SSH only accepts the private key (no password login). The FastAPI app runs as a non-root user (`roomapp`) and only listens on 127.0.0.1, so Nginx is the only way in.
- **IoT device:** set up with my own username and password (no default `pi` account). Its MQTT username and password are kept in `pi/.env` on the Pi, not in the code.
- **Secrets:** all passwords and keys live in `.env` files, which are in `.gitignore` and never committed.

## Project structure

```
server/
  main.py          FastAPI app: page routes, /api routes, error handlers
  database.py      SQLAlchemy engine, SessionLocal, get_db
  models.py        User, Reading, WindowEvent, Setting
  schemas.py       Pydantic request/response models
  auth.py          bcrypt password hashing + get_current_user (login check)
  mqtt_client.py   Subscribes to readings, sends window commands
  config.py        Loads settings and secrets from .env
  create_user.py   Creates the first login from the terminal
  templates/       layout.html, home.html, login.html, error.html
  static/          css/main.css, js/dashboard.js, icons/
pi/
  room_sensor.py   Reads the DHT22, publishes over MQTT, moves the servo
deploy/
  setup_ec2.sh     One-time installer for the EC2 server
docs/              Architecture, hardware and AWS notes
```

## Running it

**Server (local testing)**
```bash
cd server
cp .env.example .env          # fill in SESSION_SECRET
uv sync
uv run python create_user.py
uv run fastapi dev main.py
```

**Raspberry Pi**
```bash
cd pi
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # fill in MQTT details
python room_sensor.py         # or: python room_sensor.py --simulate
```

**EC2:** see [docs/aws-and-domain.md](docs/aws-and-domain.md), then run `sudo bash deploy/setup_ec2.sh <domain> <email> <repo-url>`.

## Known issues

- The DHT22 sometimes fails a read; the Pi retries up to 5 times before skipping that reading.
- If the broker is down, readings taken during that time are lost (no local buffering on the Pi yet).
- `room_sensor.py` is started by hand over SSH, so it stops if that SSH session drops. Running it as a systemd service on the Pi would fix this.
- The SG90 servo is not fitted yet. The Pi still receives the window commands over MQTT, logs them and reports the window state back, but nothing physically moves.
- If the window is opened by hand while the room is below the "close at" temperature, the automatic rule closes it again on the next reading.
- The "Latest readings" list on the dashboard only updates when the page is reloaded (the values and graph update every 10 seconds).
- SSH (port 22) is open to all IP addresses because my home IP is not fixed. It still only accepts the private key.
- Diagram is a wiring diagram, not a Fritzing sketch.
