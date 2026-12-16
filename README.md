# 🏓 iBasterisk Retro TENIS

[![Slovenčina](images/sk.png)](README.md) | [![English](images/en.png)](README_EN.md)

Retro arkádová webová hra inšpirovaná klasickým PONGom.

🌐 https://tenis.ibasterisk.eu

**[HTTP · 3087](http://127.0.0.1:3087)** · [`index.html`](index.html) · [`docker-compose.yml`](docker-compose.yml)

Pred prvou hrou vyberte režim a skontrolujte ovládanie hráčov. Adresu a port môžete zmeniť v [príklade konfigurácie](.env.example) skopírovanom do `.env`.

![🏓 iBasterisk Retro TENIS](images/preview.jpg)

## 📥 Stiahnutie a inštalácia

### Možnosť 1 – Git Clone

```bash
git clone https://github.com/ibasterisk/tenis.git
cd tenis
```

### Možnosť 2 – Download ZIP

1. Otvorte [GitHub repozitár](https://github.com/ibasterisk/tenis).
2. Kliknite na zelené tlačidlo **Code**.
3. Vyberte **Download ZIP**.
4. Rozbaľte stiahnutý archív.

### Spustenie aplikácie

Pre nastavenie IP adresy a portu použite lokálny súbor `.env` podľa `.env.example`.

Potom spustite:

```bash
docker compose up -d --build
```

Aplikácia bude dostupná na porte `3087`, na IP adrese nastavenej v Docker Compose.

**Poznámka:** Pokiaľ je repozitár súkromný, stiahnutie vyžaduje oprávnený GitHub účet.

### Univerzálna Docker konfigurácia

Pred spustením vytvorte lokálnu konfiguráciu:

1. Skopírujte `.env.example` do `.env`.
2. V `.env` nastavte `TENIS_BIND_IP` a `TENIS_PORT`.
3. Spustite `docker compose up -d --build`.

Predvolené nastavenie používa `127.0.0.1:3087`.
Pre prístup z iných zariadení nastavte LAN IP servera.

Pri aktualizácii použite `git pull` a následne
`docker compose up -d --build`.

## Funkcie

- Hra proti počítaču a režim pre dvoch hráčov
- Tri úrovne obtiažnosti
- Originálna 8-bit hudba a zvukové efekty
- Slovenské a anglické rozhranie
- Ovládanie klávesnicou a dotykom
- Responzívny dizajn
- Mobilné ikony a PWA manifest
- Docker nasadenie pomocou Nginx

## Ovládanie

| Akcia | Ovládanie |
|---|---|
| Hráč 1 | W / S |
| Hráč 2 | Šípky ↑ / ↓ |
| Pauza | Medzerník |
| Mobil | Dotykové tlačidlá |

Zápas sa hrá do 7 bodov.

## Spustenie pomocou Docker Compose

```bash
docker compose up -d --build
```

Aplikácia je statická webová hra obsluhovaná Nginxom.

Pred spustením na inom serveri upravte IP adresu a port
v súbore `docker-compose.yml`.

Predvolená konfigurácia používa `127.0.0.1:3087`.

## Technológie

HTML5 Canvas, CSS3, JavaScript, Web Audio API, Docker a Nginx.

## Autor

iBasterisk
