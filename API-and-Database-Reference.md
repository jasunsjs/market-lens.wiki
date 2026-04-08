# MarketLens - API and Database Reference

## Repository Method List:

### AuthRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `observeAuthState(): Flow<AuthState>` | \- | Supabase Auth |
| `login(email, password): AuthState` | POST | Supabase Auth |
| `logout()` | POST | Supabase Auth |

### PortfolioRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getAvailableTickers(): List<Ticker>` | GET | External API |
| `addTicker(tickerKey)` | POST | Supabase |
| `removeTicker(tickerKey)` | DELETE | Supabase |

### MarketDataRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getQuote(tickerKey): StockQuote` | GET | External API |
| `getPriceSeries(tickerKey, range): PriceSeries` | GET | External API |

### NewsRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getNewsByTicker(tickerKey): List<NewsItem>` | GET | External API |

### ExplanationRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getExplanation(eventId): AiExplanation` | GET | Supabase |
| `getStockAnalysis(tickerKey): StockAnalysis` | GET | Supabase |

### AlertsRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getAlertRules(): List<AlertRule>` | GET | Supabase |
| `addAlertRule(tickerKey, alertType, threshold, enabled)` | POST | Supabase |
| `editAlertRule(rule: AlertRule)` | PUT | Supabase |
| `deleteAlertRule(ruleId)` | DELETE | Supabase |

### EventsRepository

| Method | HTTP Request Method | Source |
|--------|---------------------|--------|
| `getEvents(): List<MarketEvent>` | GET | Supabase |
| `getEventById(eventId): MarketEvent` | GET | Supabase |
| `getEventCauses(eventId): List<EventCause>` | GET | Supabase |

## Supabase vs External API Decisions

> See notes for more information about the backend

| Data | Source |
|------|--------|
| User accounts / sessions | Supabase Auth |
| Portfolio positions | Supabase |
| Alert rules | Supabase |
| Market events | Supabase (written by backend when alert fires) |
| Alert notifications | Supabase (written by backend when alert fires) |
| Event causes | Supabase (written by backend when alert fires) |
| AI explanations | Supabase (written by backend when alert fires) |
| Stock analyses | Supabase (written by backend periodically) |
| Real-time quotes | External API |
| Price history | External API |
| News articles | External API |
| Ticker symbol search | External API |

## Database Table Schemas

> PK - Primary Key\
> FK - Foreign Key

### `Authentication`

Authentication will be handled by Supabase Auth automatically

### `portfolios`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `owner_user_id` | uuid | FK -\> auth.users, not null, cascade delete |
| `created_at` | timestamptz | not null, default now() |

### `portfolio_positions`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `portfolio_id` | uuid | FK -\> portfolios, not null, cascade delete |
| `ticker_key` | text | not null |
| `weight` | numeric | nullable |
| `added_at` | timestamptz | not null, default now() |

unique (`portfolio_id`, `ticker_key`)

### `alert_rules`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `user_id` | uuid | FK -\> auth.users, not null, cascade delete |
| `ticker_key` | text | not null |
| `alert_type` | text | not null - `PRICE_CHANGE` \| `VOLUME_SPIKE` \| `EARNINGS_ANNOUNCEMENT` |
| `threshold` | numeric | not null |
| `enabled` | boolean | not null, default true |
| `created_at` | timestamptz | not null, default now() |

### `market_events`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `ticker_key` | text | not null |
| `event_type` | text | not null - `PRICE_SPIKE_UP` \| `PRICE_SPIKE_DOWN` \| `VOLATILITY_ANOMALY` |
| `percent_move` | numeric | not null |
| `start_time` | timestamptz | not null |
| `detected_at` | timestamptz | not null, default now() |
| `price_before` | numeric | not null |
| `price_after` | numeric | not null |
| `brief_description` | text | not null |

### `alert_notifications`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `alert_rule_id` | uuid | FK -\> alert_rules, not null, cascade delete |
| `event_id` | uuid | FK -\> market_events, not null, cascade delete |
| `notified_at` | timestamptz | not null, default now() |

unique (`alert_rule_id`, `event_id`)

### `event_causes`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `event_id` | uuid | FK -\> market_events, not null, cascade delete |
| `news_item_id` | text | not null - Finnhub article ID |
| `url` | text | not null - link to source article |
| `rank` | integer | not null |
| `title` | text | not null |
| `relevance_score` | numeric | not null - 0.0–1.0 |
| `rationale` | text | not null |

### `ai_explanations`

| Column | Type | Constraints |
|--------|------|-------------|
| `event_id` | uuid | PK, FK -\> market_events, cascade delete |
| `summary` | text | not null |
| `bullets` | text\[\] | not null |
| `sentiment` | text | not null - `BULLISH` \| `BEARISH` \| `NEUTRAL` \| `MIXED` |
| `confidence` | numeric | not null - 0.0–1.0 |
| `generated_at` | timestamptz | not null, default now() |

### `stock_analyses`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | uuid | PK, default gen_random_uuid() |
| `ticker_key` | text | not null |
| `summary` | text | not null |
| `sentiment` | text | not null - `BULLISH` \| `BEARISH` \| `NEUTRAL` \| `MIXED` |
| `confidence` | numeric | not null - 0.0–1.0 |
| `generated_at` | timestamptz | not null, default now() |
