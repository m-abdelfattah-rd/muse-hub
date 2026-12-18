# Quickstart on Windows (Docker Desktop + WSL2)

Muse Hub is not supported when run natively on Windows. The cloud login needs Chromium and Xvfb, which only exist inside the Linux container. Run it through Docker Desktop.

## 1. Install WSL2

Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart Windows when asked. Check with `wsl --status` that the default version is 2.

## 2. Install Docker Desktop

1. Install Docker Desktop for Windows.
2. In Settings > General, turn on "Use the WSL 2 based engine".
3. Start Docker Desktop and wait until it says it is running.

## 3. Get the code and configure

```powershell
git clone https://github.com/Mengv0320/muse-hub.git
cd muse-hub\deploy
copy .env.example .env
notepad .env
```

In `.env` you must change `JWT_SECRET` (random, 32+ characters) and `ADMIN_PASSWORD`. Do not keep the placeholders.

## 4. Start

```powershell
docker compose up -d --build
```

Open `http://127.0.0.1:8910` and sign in with `ADMIN_USERNAME` and your `ADMIN_PASSWORD`.

## Notes

- The port is published on `127.0.0.1` only, so other machines cannot reach it. Edit the `ports:` line in `deploy/docker-compose.yml` to change that.
- Data lives in the named Docker volume `muse-hub-data`, not in a folder next to the compose file. Back it up with `docker run --rm -v muse-hub-data:/data -v ${PWD}:/backup alpine tar czf /backup/muse-data.tgz -C /data .`
- The container timezone is `Africa/Cairo`. Change `TZ` in the compose file if you need another one.
- Stop with `docker compose down`. Your data stays. Do not add `-v` unless you want to delete it.
