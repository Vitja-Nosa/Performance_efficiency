# Performance_efficiency

Dit project gebruikt Docker-containers om Redis-configuraties met hoge en lage duurzaamheid te vergelijken.

---

## Vereisten

- Docker + Docker Compose
- `redis-benchmark` geïnstalleerd en in je `PATH`

---

## Projectstructuur

```text
project/
├─ high_durability/
│  └─ docker-compose.yml
│  └─ redis.conf 
└─ low_durability/
   └─ docker-compose.yml
   └─ redis.conf
```

---

## High durability omgeving starten

```powershell
cd high_durability
docker compose up -d
```

---

## Low durability omgeving starten

```powershell
cd low_durability
docker compose up -d
```

---

## Benchmark uitvoeren

Zorg dat de gewenste Redis-omgeving (high of low durability) draait en voer dan uit:

**LET OP:** draai niet beide containers tegelijkertijd, omdat dit de resultaten kan beïnvloeden.

```powershell
redis-benchmark -t set -c 70 -d 6000 -n 100000 -P 5
```

Gebruik indien nodig extra opties zoals `-h` en `-p` als Redis niet op `localhost:6379` draait.