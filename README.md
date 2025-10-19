# 📊 Dashy Dashboard Service

- Web UI: [http://localhost:7070](http://localhost:7070)
- Customizable dashboard for organizing links and servicesd Service

This project sets up a self-hosted dashboard environment using Docker Compose:

Docker Compose contains following components:

- **[Dashy](https://github.com/Lissy93/dashy)** — a highly customizable, easy-to-use, privacy-respecting dashboard app
- **[Watchtower](https://containrrr.github.io/watchtower/)** — automatic Docker container update service

All services are connected via a custom Docker network for ease of access and internal resolution.

---

## 🐳 Docker Services

### � Dashy

- Web UI: [http://localhost:8080](http://localhost:8080)
- Customizable dashboard for organizing links and services

### � Watchtower

- Automatic container updates
- Monitors and updates Dashy container every 5 minutes

---

## 🧾 Usage

### 1. Clone this repository

```bash
git clone https://github.com/yourusername/dashy-service.git
cd dashy-service
```

### 2. Create `.env` file

Define environment variables in the `dashy/.env` file:

```dotenv
PUID=1000
PGID=1000
TZ=Europe/Kyiv
```

### 3. Run Docker Compose

```bash
docker compose up -d
```

or:

```bash
./start.sh
```

---

## 🌐 Network Configuration

All containers are attached to a custom network `dashynetwork` with static IPs:

- `dashy`: 172.38.0.2
- `watchtower`: 172.38.0.3

Subnet: `172.38.0.0/24`

---

## 📁 Volumes

- Dashy configuration is stored in `./dashy/conf.yml` and mounted into the container.
- Docker socket is mounted to Watchtower for container management.

---

## ⚠️ Notes

- Make sure port `8080` is not occupied.
- Configure your dashboard by editing `dashy/conf.yml` — see [Dashy documentation](https://dashy.to/docs) for details.
- Watchtower is scoped to only update containers with the `dashy-service` label.
- If needed, configure reverse proxy or HTTPS externally.

---

## 📄 License

MIT License
