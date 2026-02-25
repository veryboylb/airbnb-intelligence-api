# Airbnb Intelligence API

**Bounty:** https://github.com/bolivian-peru/marketplace-service-template/issues/78  
**Bounty Amount:** $75 USD

## Features

- Search by location, dates, guests
- Extract: pricing, availability, reviews, host data
- Market stats: ADR, occupancy, revenue potential
- Mobile proxy support
- x402 payment ready

## Usage

```bash
pip install -r requirements.txt
python main.py
```

## Endpoints

- `GET /search?location=Miami+Beach&checkin=2026-03-01&guests=2`
- `GET /market-stats/Miami+Beach`
- `GET /health`

## License

MIT
