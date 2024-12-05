## Database Naming Conventions

### 1 Database Name

- Use **lowercase letters**.
- Separate words with **underscores** (e.g., `user_management`, `inventory_system`).
- Keep the name **short but descriptive**.
- Avoid using reserved keywords or special characters.
- Follow a consistent **project or domain prefix** if applicable (e.g., `crm_users`, `shop_orders`).

### 2 Collection/Table Name

- Use **plural nouns** for collections or table in MongoDB or MySQL (e.g., `users`, `orders`).
- Keep names **contextual and meaningful**.
- Avoid abbreviations unless widely understood.
- Stick to **snake\_case**.

### 3 Document Keys/Column Names

- Use **camelCase** for MongoDB document keys (e.g., `firstName`, `lastName`).
- Use **snake\_case** for MySQL column names (e.g., `first_name`, `last_name`).
- Keep names descriptive but concise.
- Avoid using special characters or reserved words.
- Use consistent **prefixes or suffixes** where applicable (e.g., `created_at`, `is_active`).

### 4 Enum Type Data Key Names

- Use **uppercase with underscores** for enum values (e.g., `PENDING`, `APPROVED`).
- For keys, use **camelCase** in MongoDB and **snake\_case** in MySQL.
- Use consistent and descriptive names (e.g., `status`, `order_type`).

### Naming Conventions Recap

| Entity            | MongoDB Style       | MySQL Style           |
| ----------------- | ------------------- | --------------------- |
| Database Name     | `snake_case`        | `snake_case`          |
| Collection Name   | `plural_snake_case` | `singular_snake_case` |
| Field/Column Name | `camelCase`         | `snake_case`          |
| Enum Value        | `UPPER_CASE`        | `UPPER_CASE`          |
