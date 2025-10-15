# Data Model: Baseline Specification

**Date**: 2025-10-15

## Entities

### User
- id, email, password_hash, roles[], created_at, updated_at

### ContentItem
- id, title, body, media[], status{draft, review, published}, version, created_at, updated_at

### Product
- id, name, description, price, media[], active, created_at, updated_at

### Order
- id, user_id, items[], subtotal, tax, total, status, created_at, updated_at

### PaymentEvent
- id, order_id, provider, event_type, amount, status, occurred_at, raw_payload_ref

## Relationships
- User 1..* Order
- Order 1..* PaymentEvent
- ContentItem versions maintain lineage by version field

## Validation
- User.email valid and unique
- Product.price >= 0
- Order.total = subtotal + tax
- ContentItem.status transitions draft → review → published (no backwards without new version)

## Roles → Permissions (Reference)
- Visitor: read content, view products
- Customer: all Visitor + manage account, place orders
- Editor: create/edit content, upload media, publish
- Admin: manage users and roles, configure settings, view audits
