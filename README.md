# FIT4110 Lab 02 - OpenAPI Contract

## Service
Core Business Service (A6)

## Pair
Core Business → Access Gate

## Description
Repo này dùng cho Lab 02 - thực hành đàm phán và viết OpenAPI 3.1 theo hướng contract-first cho hệ thống Smart Campus.

## Main Artefacts
- `openapi.yaml`
- `negotiation-log.md`
- `VERSIONING.md`
- `docs/analysis-provider.md`
- `docs/analysis-consumer.md`
- `evidence/buoi-02/`

## Mock Server
```bash
prism mock openapi.yaml --port 4010
```

## Lint OpenAPI
```bash
spectral lint openapi.yaml
```
