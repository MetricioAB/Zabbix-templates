# Bredbandskollen

## Översikt

Zabbix template för att övervaka din Internethastighet via Bredbandskollen (CLI).

## Systemkrav

- Zabbix 7.0 eller senare
- Bredbandskollen CLI
- Zabbix Agent 2 / Zabbix Agent (Active Mode)

## Installation

### 1. Bredbandskollen CLI

Binären (CLI) för bredbandskollen installeras på en server eller klient där Zabbix Agent / Zabbix Agent 2 är installerad.

Nedladdning görs från följande sida: https://www.bredbandskollen.se/om/mer-om-bbk/bredbandskollen-cli/

**Exempel Ubuntu/Debian**

```bash
cd ~
wget https://frontend.bredbandskollen.se/download/bbk-cli_1.0.0_amd64.deb
sudo apt install ./bbk-cli_1.0.0_amd64.deb
```

**Exempel RasberryPi**

```bash
cd ~
wget https://frontend.bredbandskollen.se/download/bbk_cli_linux_aarch64-1.0
sudo cp bbk_cli_linux_aarch64-1.0 /usr/bin/bbk_cli
sudo chmod +x /usr/bin/bbk_cli
```

### 2. Loggfil för mätdata

Bredbandskollen CLI kommer att skriva resultat av mätning till en loggfil som Zabbix agent läser av.

**Skapa loggfil**

```bash
sudo mkdir /var/log/bbk
sudo touch /var/log/bbk/bbk.log
sudo chown -R zabbix:zabbix /var/log/bbk/
sudo chmod -R 755 /var/log/bbk
```

**Skapa logrotate (exempel debian)**

```
sudo vi /etc/logrotate.d/bbk_cli
```

**Innehåll /etc/logrotate.d/bbk_cli**

```text
/var/log/bbk/bbk.log {
    daily
    rotate 2
    compress
    delaycompress
    missingok
    notifempty
    create 0644 zabbix zabbix
}
```

### 3. Testa

Vi kan nu göra en test för att titta på hur mätdata presenteras. Kör följande för att göra en mätning

```bash
bbk_cli --live --quiet
2.23105 42.5407 52.7248 sth113b5a536
```

Resultatet visar

```
2.23105 => Latency (ms)
42.5407 => Download speed (Mbit/s)
51.619 = Upload speed (MBit/s)
```

### 4. Skapa crontab job för att köra scriptet

Ett crontab job kör bbk_cli var 15 minut.

```
sudo vi /etc/cron.d/bbk_cli
```

**Innehåll**

```text
# <time>        <user>  <command>
*/15 * * * *       zabbix  /usr/bin/bbk_cli --live --quiet --out=/var/log/bbk/bbk.log
```

(kör kommando var 15 minut)

Starta om crontab

```
sudo systemctl restart cron
```

## Dokumentation

### Macros

| Name                              | Description | Default               | Type       |
| --------------------------------- | ----------- | --------------------- | ---------- |
| {$BBK.LOGPATH}                    | <p> - </p>  | `/var/log/bbk/bbk.log`|Text macro |

### Items

### Triggers

### Discovery Rules

Inga discovery rules i denna template
