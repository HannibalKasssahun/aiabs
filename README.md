# AiABS - AI-Powered Antibiotic Stewardship Platform

> MVP for Ethiopian hospital antibiotic stewardship — offline-capable, mobile-first.

## Overview

AiABS helps physicians in Ethiopian hospitals prescribe antibiotics appropriately by:
1. Evaluating prescriptions against WHO AWaRe guidelines + local Ethiopian protocols
2. Providing real-time AI-powered feedback with alternatives
3. Tracking hospital-level antibiotic consumption trends

## Quick Start

```bash
# Backend API
cd backend && npm install && npm run dev

# Frontend (from root)
cd frontend && npm install && npm start

# Run with Docker
docker-compose up -d
```

## Documentation

- [Architecture](ARCHITECTURE.md)
- [API Specification](docs/API.md)
- [Clinical Guidelines](docs/GUIDELINES.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Offline Sync Protocol](docs/OFFLINE_SYNC.md)

## License

MIT