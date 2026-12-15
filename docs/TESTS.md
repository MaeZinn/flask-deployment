# Testprocedure en testresultaten – lab MaeZinn

Omgeving: **CML Free** in VMware Workstation (NAT-netwerk VMnet8 192.168.113.0/24).
Beheerstation: Windows-pc (Git Bash). Server: ubuntu-te (10.123.0.254).
Datum: **__-__-____** · extern IP router-1: **192.168.113.133**

> Teamwerk met Zakaria Zairaf. De tabellen hieronder vul je in met de resultaten van **jouw** lab.
> De logs van elke run komen automatisch in `docs/testresultaten/`.

## 1. Netwerk (router-1)

| Test | Commando | Resultaat |
|---|---|---|
| Extern IP | `show ip interface brief` | ☐ Ethernet0/0 `192.168.113.133` (External Connector in **System Bridge**) |
| NAT-regels | `show running-config \| include ip nat` | ☐ overload + static 2222 / 50505 / 55555 |
| Static PAT SSH | pc → `192.168.113.133:2222` | ☐ banner `OpenSSH ... Ubuntu` |
| Internet vanaf server | `ping 8.8.8.8` op ubuntu-te | ☐ |

## 2. Deel 1 – venv (`./client/deploy.sh venv`)

| Test | Resultaat |
|---|---|
| Deploy-duur | ☐ … s |
| test_intern | ☐ …/7 |
| test_extern | ☐ …/10 |
| flask_app via `http://192.168.113.133:50505` | ☐ |
| flask_app_login via `http://192.168.113.133:55555` | ☐ |

## 3. Deel 2 – Docker (`./client/deploy.sh docker`)

| Test | Resultaat |
|---|---|
| Deploy-duur | ☐ … s |
| `docker ps` (2 containers, `unless-stopped`) | ☐ |
| test_intern | ☐ …/7 |
| test_extern | ☐ …/10 |
| Accounts blijven bewaard na redeploy (volume `flask-login-data`) | ☐ |

## 4. Gewijzigde app opnieuw deployen

1. `APP_VERSION` in `flask_app/app.py` aanpassen (bv. 1.0 → 1.1), `git commit` + `git push`.
2. `./client/deploy.sh docker` (of `venv`).
3. `curl http://192.168.113.133:50505/health` → ☐ toont de nieuwe versie.

## 5. Interne client (client-1, 10.123.0.253) – CML-console

| Commando | Resultaat |
|---|---|
| `wget -qO- http://10.123.0.254:5050/health` | ☐ |
| `wget -qO- http://10.123.0.254:5555/health` | ☐ |

## 6. Automatisch herstarten na een kill

### 6a. venv – systemd (`Restart=always`)
```
sudo kill -9 $(systemctl show -p MainPID --value flask_app) $(systemctl show -p MainPID --value flask_app_login)
sleep 5; systemctl show -p ActiveState -p MainPID -p NRestarts flask_app flask_app_login
```
Resultaat: ☐ nieuwe PID's, `active`, `NRestarts=1`, beide /health OK.

### 6b. Docker – restart policy
```
sudo kill -9 $(docker inspect -f '{{.State.Pid}}' flask_app flask_app_login)
sleep 5; docker ps
```
Resultaat: ☐ containers terug `Up`, RestartCount verhoogd.

## 7. Conclusie

…
