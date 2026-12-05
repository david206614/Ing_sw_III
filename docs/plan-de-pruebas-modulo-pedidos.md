# Plan de Pruebas — Módulo de Gestión de Pedidos, Guías QR, OTP y Tracking

- **Proyecto:** LogistiX (DropFlow) — Ingeniería de Software III (FI303290 · UNIAJC · 2026-2)
- **Identificador:** `TP-DROPFLOW-MOD-ORDERS-01` (IEEE 829 / ISTQB)
- **Equipo:** Bryner David Zúñiga Valencia (PO), Karen Yiscell Muelas Aranda (SM), David Fernando Castro López (Dev Full Stack / QA)
- **Resultado global:** **39 / 39 pruebas aprobadas**, **94.26% cobertura** (`pytest-cov` con branch coverage), **8 / 8 checks en verde** en GitHub Actions.

## Matriz de Casos de Prueba

| ID | Caso de Prueba | Entrada / Acción | Resultado Esperado | Evidencia |
| :-: | :--- | :--- | :--- | :--- |
| `CP-01` | Registro válido de pedido | `POST /api/v1/orders` con `X-Tenant-ID` y payload completo | HTTP `201`, estado `CREATED`, guía `DF-XXXXXXXX` | `test_orders_api.py` |
| `CP-02` | Validación de payload incompleto | `POST /api/v1/orders` con campos vacíos/inválidos | HTTP `422 Unprocessable Entity` | `test_orders_api.py` |
| `CP-03` | Generación de guía digital QR | `GET /api/v1/orders/{id}/waybill` y `/qr.svg` | HTTP `200`, SVG y Data URI apuntando a `/track/{code}` | `test_orders_api.py` |
| `CP-04` | Transición ilegal de estado | `PATCH /status` de `CREATED` directo a `DELIVERED` | HTTP `409 Conflict` | `test_orders_api.py` |
| `CP-05` | Aislamiento multitenant cruzado | Tenant A consulta/edita pedido de Tenant B | HTTP `404` en In-Memory y SQLAlchemy | `test_multitenant_isolation.py` |
| `CP-06` | Entrega con firma digital | `POST /deliver` con firma corta y luego PNG DataURL | HTTP `400` firma vacía; HTTP `200` `DELIVERED` + `SIGNATURE` | `test_delivery_proof_otp.py` |
| `CP-07` | Entrega con OTP (válido/erróneo/expirado) | `POST /otp` + `POST /deliver` | HTTP `400` inválido/expirado; HTTP `200` `DELIVERED` + `OTP` | `test_delivery_proof_otp.py` |
| `CP-08` | Redis Cache-Aside e invalidación | `GET /public/track/{code}` x2 + `PATCH` + `GET` | `X-Cache: MISS -> HIT -> invalidación -> MISS` | `test_cache_aside.py` + CI Docker Redis |
| `CP-09` | JWT anti-adulteración y RBAC | Token alterado; rol `COURIER` en `/admin/billing-summary` | HTTP `401` token alterado; HTTP `403` `COURIER` | `test_security_jwt_rbac.py` |
| `CP-10` | Frontera Hexagonal (AST) | Inspección AST de `backEnd/app/domain/` | 0 imports de frameworks/ORM/Redis/adaptadores | `test_architecture.py` |
| `CP-11` | Escenarios BDD Gherkin | `pytest tests/bdd` sobre `despacho_completo.feature` | 4 / 4 escenarios Gherkin en verde | `test_despacho_bdd.py` |
| `CP-12` | Wiring Oracle Thin, FK y VPD | URL encoding `oracledb`, FK `tenants`, hooks PL/SQL | Upsert FK ok; `set_tenant`/`set_public_tracking` ejecutados | `test_oracle_wiring.py` |
