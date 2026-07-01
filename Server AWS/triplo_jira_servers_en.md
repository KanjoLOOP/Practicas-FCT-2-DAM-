# Triplo — Jira Planning · Server & Infrastructure Team
> Stack: AWS EC2 · Ubuntu 24 LTS · Docker · Supabase self-hosted · Nginx · PostgreSQL 16 + PostGIS  
> Team: 2 developers (DEV1, DEV2) · v1.0 · March 2026

---

## 1. Coding conventions

| Level | Prefix | Example | Associated Git branch |
|-------|--------|---------|----------------------|
| EPIC  | `SRV-EP-NN` | `SRV-EP-01` | — |
| BLOCK | `SRV-BL-NN` | `SRV-BL-01` | — |
| TASK  | `SRV-TK-NNN` | `SRV-TK-001` | `infra/SRV-TK-001-description` |

> **Branch rule:** every task creates a branch following the format `infra/SRV-TK-NNN-kebab-desc`. Merging to `main` requires a PR reviewed by the other team member.

---

## 2. EPIC summary

| Code | EPIC | Lead |
|------|------|------|
| `SRV-EP-01` | AWS Infrastructure & Networking | DEV1 |
| `SRV-EP-02` | Software installation on instances | DEV1 + DEV2 (parallel) |
| `SRV-EP-03` | Security, SSH and HTTPS/SSL | DEV1 + DEV2 (parallel) |
| `SRV-EP-04` | Database: initialisation and RLS | DEV2 |
| `SRV-EP-05` | Repository integration and deploy flow | DEV1 + DEV2 (parallel) |
| `SRV-EP-06` | Automated backups to S3 | DEV2 |
| `SRV-EP-07` | POI and danger zone loading scripts | DEV1 |
| `SRV-EP-08` | AMI images and documentation | DEV1 + DEV2 |

---

## 3. Parallelism matrix by sprint

The dependency architecture allows DEV1 and DEV2 to work in parallel from day one. DEV1 focuses on infrastructure, networking and POIs. DEV2 handles application software, database and backups.

```
WEEK          DEV 1                              DEV 2
─────────────────────────────────────────────────────────
W1            VPC + SGs + Supabase EC2           Dashboard EC2 + Frontend EC2
W2            Nginx + SSL Dashboard/Frontend     PHP + Node.js on Dashboard/Frontend
W3            Supabase Docker install            DB init + RLS + PostGIS
W4            SSH hardening (all instances)      S3 backups + pg_cron
W5            POI scripts (OSM + AI)             Deploy scripts + Sentry
W6            Danger zones + POI pipeline test   AMI creation + runbooks
W7            Infrastructure documentation       Deploy + restore runbooks
```

> Tasks in W3–W7 have logical dependencies on W1–W2 (instances must exist before they can be configured). Tasks within the same sprint row are independent between DEV1 and DEV2.

---

## 4. Full breakdown EPIC → BLOCK → TASK

---

### SRV-EP-01 · AWS Infrastructure & Networking

#### SRV-BL-01 · VPC, subnets and security groups

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-001` | Create VPC with public and private subnets (CIDR /16) | DEV1 | — | `infra/SRV-TK-001-vpc-creation` |
| `SRV-TK-002` | Create Internet Gateway and route tables | DEV1 | SRV-TK-001 | `infra/SRV-TK-002-igw-routing` |
| `SRV-TK-003` | Create Security Group `sg-supabase`: SSH from admin IPs + all internal VPC traffic | DEV1 | SRV-TK-001 | `infra/SRV-TK-003-sg-supabase` |
| `SRV-TK-004` | Create Security Group `sg-dashboard`: admin SSH + public port 443 + internal VPC traffic | DEV1 | SRV-TK-001 | `infra/SRV-TK-004-sg-dashboard` |
| `SRV-TK-005` | Create Security Group `sg-frontend`: admin SSH + public port 443 + internal VPC traffic | DEV1 | SRV-TK-001 | `infra/SRV-TK-005-sg-frontend` |

#### SRV-BL-02 · EC2 instance — Supabase

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-006` | Launch EC2 Ubuntu 24 LTS for Supabase (min t3.medium, 50 GB gp3 EBS) | DEV1 | SRV-TK-003 | `infra/SRV-TK-006-ec2-supabase` |
| `SRV-TK-007` | Assign Elastic IP to Supabase instance | DEV1 | SRV-TK-006 | `infra/SRV-TK-007-eip-supabase` |
| `SRV-TK-008` | Create and attach additional 100 GB EBS volume for PostgreSQL data | DEV1 | SRV-TK-006 | `infra/SRV-TK-008-ebs-supabase-data` |

#### SRV-BL-03 · EC2 instance — Dashboard (Laravel)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-009` | Launch EC2 Ubuntu 24 LTS for Dashboard (min t3.small, 30 GB gp3 EBS) | DEV2 | SRV-TK-004 | `infra/SRV-TK-009-ec2-dashboard` |
| `SRV-TK-010` | Assign Elastic IP to Dashboard instance | DEV2 | SRV-TK-009 | `infra/SRV-TK-010-eip-dashboard` |
| `SRV-TK-011` | Verify internal VPC connectivity: Dashboard → Supabase (ping + PostgreSQL port 5432) | DEV2 | SRV-TK-009, SRV-TK-006 | `infra/SRV-TK-011-verify-vpc-dashboard` |

#### SRV-BL-04 · EC2 instance — Frontend (Next.js)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-012` | Launch EC2 Ubuntu 24 LTS for Frontend (min t3.small, 30 GB gp3 EBS) | DEV2 | SRV-TK-005 | `infra/SRV-TK-012-ec2-frontend` |
| `SRV-TK-013` | Assign Elastic IP to Frontend instance | DEV2 | SRV-TK-012 | `infra/SRV-TK-013-eip-frontend` |
| `SRV-TK-014` | Verify internal VPC connectivity: Frontend → Supabase (ping + port 5432) | DEV2 | SRV-TK-012, SRV-TK-006 | `infra/SRV-TK-014-verify-vpc-frontend` |

---

### SRV-EP-02 · Software installation on instances

#### SRV-BL-05 · Supabase self-hosted (Supabase instance)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-015` | Install Docker CE + Docker Compose v2 on Supabase instance | DEV1 | SRV-TK-006 | `infra/SRV-TK-015-docker-supabase` |
| `SRV-TK-016` | Clone official supabase/supabase repository and configure `.env` with secrets | DEV1 | SRV-TK-015 | `infra/SRV-TK-016-supabase-deploy` |
| `SRV-TK-017` | Run `docker compose up -d` and verify all services start successfully | DEV1 | SRV-TK-016 | `infra/SRV-TK-017-supabase-start` |
| `SRV-TK-018` | Restrict Supabase Studio panel access to admin IPs only (Nginx + basic auth) | DEV1 | SRV-TK-017 | `infra/SRV-TK-018-studio-access` |
| `SRV-TK-019` | Enable PostGIS extension on the Supabase PostgreSQL instance | DEV1 | SRV-TK-017 | `infra/SRV-TK-019-postgis-enable` |

#### SRV-BL-06 · PHP/Laravel stack (Dashboard instance)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-020` | Install PHP 8.3 + Laravel-required extensions (pdo, mbstring, xml, zip, bcmath, curl) | DEV2 | SRV-TK-009 | `infra/SRV-TK-020-php-install` |
| `SRV-TK-021` | Install Composer globally | DEV2 | SRV-TK-020 | `infra/SRV-TK-021-composer-install` |
| `SRV-TK-022` | Install Node.js 20 LTS + npm (for Vite/Mix asset compilation) | DEV2 | SRV-TK-009 | `infra/SRV-TK-022-node-dashboard` |
| `SRV-TK-023` | Install Nginx on Dashboard instance | DEV2 | SRV-TK-009 | `infra/SRV-TK-023-nginx-dashboard` |
| `SRV-TK-024` | Create `deploy` system user with minimal permissions for deploy operations | DEV2 | SRV-TK-009 | `infra/SRV-TK-024-deploy-user-dashboard` |

#### SRV-BL-07 · Node.js/Next.js stack (Frontend instance)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-025` | Install Node.js 20 LTS + npm on Frontend instance | DEV1 | SRV-TK-012 | `infra/SRV-TK-025-node-frontend` |
| `SRV-TK-026` | Install PM2 globally to manage Next.js process as a daemon | DEV1 | SRV-TK-025 | `infra/SRV-TK-026-pm2-install` |
| `SRV-TK-027` | Install Nginx on Frontend instance | DEV1 | SRV-TK-012 | `infra/SRV-TK-027-nginx-frontend` |
| `SRV-TK-028` | Create `deploy` system user with minimal permissions | DEV1 | SRV-TK-012 | `infra/SRV-TK-028-deploy-user-frontend` |

---

### SRV-EP-03 · Security, SSH and HTTPS/SSL

#### SRV-BL-08 · SSH hardening on all instances

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-029` | Generate ed25519 SSH key pairs for each admin team member | DEV1 | — | `infra/SRV-TK-029-ssh-keygen` |
| `SRV-TK-030` | Distribute public keys to `authorized_keys` on all 3 instances | DEV1 | SRV-TK-029 | `infra/SRV-TK-030-ssh-keys-distribute` |
| `SRV-TK-031` | Disable password authentication in SSH (`PasswordAuthentication no`) on all 3 instances | DEV1 | SRV-TK-030 | `infra/SRV-TK-031-ssh-password-disable` |
| `SRV-TK-032` | Change SSH port to non-standard and restrict access to admin IPs in `/etc/ssh/sshd_config` | DEV1 | SRV-TK-031 | `infra/SRV-TK-032-ssh-port-restrict` |
| `SRV-TK-033` | Install and configure `fail2ban` with SSH jail on all 3 instances | DEV2 | SRV-TK-009, SRV-TK-012 | `infra/SRV-TK-033-fail2ban` |
| `SRV-TK-034` | Configure UFW: deny all by default, open only required ports on each instance | DEV2 | SRV-TK-033 | `infra/SRV-TK-034-ufw-rules` |
| `SRV-TK-035` | Enable `unattended-upgrades` for automatic security patches on all 3 instances | DEV2 | SRV-TK-034 | `infra/SRV-TK-035-unattended-upgrades` |

#### SRV-BL-09 · SSL/HTTPS (Dashboard and Frontend)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-036` | Configure DNS: point `dashboard.triplo.app` to Dashboard IP and `app.triplo.app` to Frontend IP | DEV1 | SRV-TK-010, SRV-TK-013 | `infra/SRV-TK-036-dns-config` |
| `SRV-TK-037` | Install Certbot + Nginx plugin on Dashboard instance | DEV1 | SRV-TK-023, SRV-TK-036 | `infra/SRV-TK-037-certbot-dashboard` |
| `SRV-TK-038` | Issue and configure Let's Encrypt SSL certificate for `dashboard.triplo.app` | DEV1 | SRV-TK-037 | `infra/SRV-TK-038-ssl-dashboard` |
| `SRV-TK-039` | Install Certbot + Nginx plugin on Frontend instance | DEV1 | SRV-TK-027, SRV-TK-036 | `infra/SRV-TK-039-certbot-frontend` |
| `SRV-TK-040` | Issue and configure Let's Encrypt SSL certificate for `app.triplo.app` | DEV1 | SRV-TK-039 | `infra/SRV-TK-040-ssl-frontend` |
| `SRV-TK-041` | Configure Nginx vhost Dashboard: reverse proxy → Laravel (port 8000 or socket) + HTTPS redirect | DEV2 | SRV-TK-038 | `infra/SRV-TK-041-nginx-vhost-dashboard` |
| `SRV-TK-042` | Configure Nginx vhost Frontend: reverse proxy → Next.js (port 3000) + HTTPS redirect | DEV2 | SRV-TK-040 | `infra/SRV-TK-042-nginx-vhost-frontend` |
| `SRV-TK-043` | Configure automatic certificate renewal (cron certbot renew) | DEV2 | SRV-TK-038, SRV-TK-040 | `infra/SRV-TK-043-ssl-autorenewal` |

---

### SRV-EP-04 · Database: initialisation and RLS

#### SRV-BL-10 · DDL script execution

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-044` | Run `triplo_setup.sql` in full against the Supabase PostgreSQL instance | DEV2 | SRV-TK-019 | `infra/SRV-TK-044-ddl-execute` |
| `SRV-TK-045` | Verify creation of all 20 tables, 1 view, 3 functions, indexes and triggers | DEV2 | SRV-TK-044 | `infra/SRV-TK-045-ddl-verify` |
| `SRV-TK-046` | Confirm seed data insertion for `subscription_plans` (Basic, Plus, Premium) | DEV2 | SRV-TK-044 | `infra/SRV-TK-046-seed-verify` |

#### SRV-BL-11 · Row Level Security (RLS)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-047` | Enable RLS on all tables in the `public` schema (20 tables) | DEV2 | SRV-TK-045 | `infra/SRV-TK-047-rls-enable` |
| `SRV-TK-048` | Create RLS policies for `profiles`: user can only read and edit their own profile | DEV2 | SRV-TK-047 | `infra/SRV-TK-048-rls-profiles` |
| `SRV-TK-049` | Create RLS policies for `groups` and `group_members`: user accesses only groups where they are an active member | DEV2 | SRV-TK-047 | `infra/SRV-TK-049-rls-groups` |
| `SRV-TK-050` | Create RLS policies for `messages`, `message_reads`, `media`: access restricted to group members | DEV2 | SRV-TK-047 | `infra/SRV-TK-050-rls-comms-media` |
| `SRV-TK-051` | Create RLS policies for `location_snapshots`: user can only insert their own position | DEV2 | SRV-TK-047 | `infra/SRV-TK-051-rls-locations` |
| `SRV-TK-052` | Create RLS policies for accounts module (`trip_expenses`, `expense_splits`, `trip_contributions`, `expense_settlements`) | DEV2 | SRV-TK-047 | `infra/SRV-TK-052-rls-expenses` |
| `SRV-TK-053` | Create RLS policies for `subscriptions`, `invoices`: user sees only their own records | DEV2 | SRV-TK-047 | `infra/SRV-TK-053-rls-billing` |
| `SRV-TK-054` | Create RLS policies for `offers`, `points_of_interest`: public read, write only via service_role | DEV2 | SRV-TK-047 | `infra/SRV-TK-054-rls-public-readonly` |
| `SRV-TK-055` | Create `dashboard_service` PostgreSQL user with service_role privileges for the Laravel Dashboard | DEV2 | SRV-TK-047 | `infra/SRV-TK-055-dashboard-db-user` |
| `SRV-TK-056` | Integration test: verify RLS policies block cross-user data access using test accounts | DEV2 | SRV-TK-048-054 | `infra/SRV-TK-056-rls-integration-test` |

---

### SRV-EP-05 · Repository integration and deploy flow

#### SRV-BL-12 · Dashboard repository and deploy (Laravel)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-057` | Generate SSH deploy key for Dashboard repository and add as Deploy Key on GitHub | DEV2 | SRV-TK-024 | `infra/SRV-TK-057-deploy-key-dashboard` |
| `SRV-TK-058` | Clone Dashboard repository to `/var/www/dashboard`, configure `deploy` user permissions | DEV2 | SRV-TK-057 | `infra/SRV-TK-058-clone-dashboard` |
| `SRV-TK-059` | Create and configure production `.env` for Laravel (DB, Supabase URL, Stripe keys, etc.) | DEV2 | SRV-TK-058 | `infra/SRV-TK-059-env-dashboard` |
| `SRV-TK-060` | Run `composer install --no-dev`, `php artisan key:generate`, `php artisan migrate` | DEV2 | SRV-TK-059 | `infra/SRV-TK-060-laravel-init` |
| `SRV-TK-061` | Configure Laravel queue worker as `systemd` service with automatic restart | DEV2 | SRV-TK-060 | `infra/SRV-TK-061-queue-worker` |
| `SRV-TK-062` | Write `deploy-dashboard.sh`: git pull + composer install + npm run build + artisan migrate + restart workers | DEV2 | SRV-TK-061 | `infra/SRV-TK-062-deploy-script-dashboard` |

#### SRV-BL-13 · Frontend repository and deploy (Next.js)

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-063` | Generate SSH deploy key for Frontend repository and add as Deploy Key on GitHub | DEV1 | SRV-TK-028 | `infra/SRV-TK-063-deploy-key-frontend` |
| `SRV-TK-064` | Clone Frontend repository to `/var/www/frontend`, configure `deploy` user permissions | DEV1 | SRV-TK-063 | `infra/SRV-TK-064-clone-frontend` |
| `SRV-TK-065` | Create and configure production `.env.local` for Next.js (Supabase URL, anon key, Stripe, Mapbox) | DEV1 | SRV-TK-064 | `infra/SRV-TK-065-env-frontend` |
| `SRV-TK-066` | Run `npm install` + `npm run build` and verify build completes without errors | DEV1 | SRV-TK-065 | `infra/SRV-TK-066-nextjs-build` |
| `SRV-TK-067` | Configure PM2 ecosystem: `pm2 start ecosystem.config.js`, enable `pm2 startup` | DEV1 | SRV-TK-066 | `infra/SRV-TK-067-pm2-config` |
| `SRV-TK-068` | Write `deploy-frontend.sh`: git pull + npm install + npm run build + pm2 restart | DEV1 | SRV-TK-067 | `infra/SRV-TK-068-deploy-script-frontend` |

#### SRV-BL-14 · Monitoring with Sentry

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-069` | Create Sentry project for Dashboard (PHP/Laravel) and integrate Sentry Laravel SDK | DEV2 | SRV-TK-060 | `infra/SRV-TK-069-sentry-dashboard` |
| `SRV-TK-070` | Create Sentry project for Frontend (Next.js) and integrate `@sentry/nextjs` | DEV1 | SRV-TK-066 | `infra/SRV-TK-070-sentry-frontend` |

---

### SRV-EP-06 · Automated backups to S3

#### SRV-BL-15 · S3 bucket and IAM

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-071` | Create S3 bucket `triplo-backups` with versioning enabled and SSE-S3 encryption | DEV2 | — | `infra/SRV-TK-071-s3-bucket` |
| `SRV-TK-072` | Configure lifecycle policy: move to Glacier after 30 days, delete after 1 year | DEV2 | SRV-TK-071 | `infra/SRV-TK-072-s3-lifecycle` |
| `SRV-TK-073` | Create IAM user `triplo-backup` with minimal policy (`s3:PutObject`, `s3:GetObject` on `triplo-backups/*`) | DEV2 | SRV-TK-071 | `infra/SRV-TK-073-iam-backup-user` |
| `SRV-TK-074` | Install and configure AWS CLI on Supabase instance with backup user credentials | DEV2 | SRV-TK-073, SRV-TK-006 | `infra/SRV-TK-074-awscli-config` |

#### SRV-BL-16 · Backup scripts

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-075` | Write `backup-db.sh`: `pg_dump` with gzip compression + upload to S3 with timestamped path | DEV2 | SRV-TK-074 | `infra/SRV-TK-075-backup-db-script` |
| `SRV-TK-076` | Write `backup-storage.sh`: `aws s3 sync` from Supabase Storage (internal bucket) to backup bucket | DEV2 | SRV-TK-074 | `infra/SRV-TK-076-backup-storage-script` |
| `SRV-TK-077` | Configure daily cron: DB backup at 03:00 UTC, storage backup at 04:00 UTC | DEV2 | SRV-TK-075, SRV-TK-076 | `infra/SRV-TK-077-backup-cron` |
| `SRV-TK-078` | Add email/Slack alert in `backup-db.sh` if the backup fails (exit code != 0) | DEV2 | SRV-TK-075 | `infra/SRV-TK-078-backup-alert` |
| `SRV-TK-079` | Test full restore from S3 backup on a test instance and document the steps | DEV2 | SRV-TK-077 | `infra/SRV-TK-079-restore-test` |

#### SRV-BL-17 · Automated database maintenance

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-080` | Configure `pg_cron` to delete `location_snapshots` older than 30 days (daily at 03:30 UTC) | DEV2 | SRV-TK-045 | `infra/SRV-TK-080-pgcron-locations` |
| `SRV-TK-081` | Configure `pg_cron` for weekly `VACUUM ANALYZE` on high-volume tables | DEV2 | SRV-TK-045 | `infra/SRV-TK-081-pgcron-vacuum` |

---

### SRV-EP-07 · POI and danger zone loading scripts

#### SRV-BL-18 · Data extraction from external APIs

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-082` | Research and document available APIs: OpenStreetMap Overpass, Google Places, Foursquare | DEV1 | — | `infra/SRV-TK-082-poi-api-research` |
| `SRV-TK-083` | Write Python script `extract_osm_pois.py`: Overpass API query by category (restaurant, hotel, monument, viewpoint, transport) for a geographic bounding box | DEV1 | SRV-TK-082 | `infra/SRV-TK-083-osm-extract` |
| `SRV-TK-084` | Write Python script `extract_danger_zones.py`: extract danger zone polygons from OSM (natural=cliff, flood_prone, fire_hazard) as PostGIS geometries | DEV1 | SRV-TK-082 | `infra/SRV-TK-084-danger-zones-extract` |
| `SRV-TK-085` | Write `normalize_poi(raw_osm)` function: map OSM fields → `points_of_interest` schema (name, category, lat/lon, address, website, phone, opening_hours) | DEV1 | SRV-TK-083 | `infra/SRV-TK-085-poi-normalize` |
| `SRV-TK-086` | Write deduplication function: detect duplicate POIs by geographic proximity (< 20m) and similar name | DEV1 | SRV-TK-085 | `infra/SRV-TK-086-poi-dedup` |

#### SRV-BL-19 · AI enrichment

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-087` | Integrate Claude/OpenAI API to enrich POI descriptions: input name+category+raw_data → output description in ES and EN | DEV1 | SRV-TK-085 | `infra/SRV-TK-087-ai-enrich-descriptions` |
| `SRV-TK-088` | Integrate automatic POI category classification using AI when OSM tags are ambiguous (OSM tags → `poi_category` enum) | DEV1 | SRV-TK-087 | `infra/SRV-TK-088-ai-categorize` |
| `SRV-TK-089` | Add rate limiting and caching on AI API calls to control costs | DEV1 | SRV-TK-088 | `infra/SRV-TK-089-ai-ratelimit` |

#### SRV-BL-20 · Database loading

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-090` | Write `load_pois.py`: bulk insert into `points_of_interest` with `source='ia_script'`, `is_verified=false`, `raw_data` set to original AI response | DEV1 | SRV-TK-086, SRV-TK-088 | `infra/SRV-TK-090-poi-bulk-insert` |
| `SRV-TK-091` | Write `load_danger_zones.py`: insert polygons into `zone_geometry` (PostGIS POLYGON) with `category='danger_zone'` | DEV1 | SRV-TK-084 | `infra/SRV-TK-091-danger-zones-insert` |
| `SRV-TK-092` | Full pipeline test: extract → normalise → deduplicate → AI enrich → insert for a test area (e.g. Las Palmas de Gran Canaria) | DEV1 | SRV-TK-090, SRV-TK-091 | `infra/SRV-TK-092-poi-pipeline-test` |
| `SRV-TK-093` | Configure monthly cron for POI refresh (re-extraction + upsert by `external_id`) | DEV1 | SRV-TK-092 | `infra/SRV-TK-093-poi-cron-refresh` |
| `SRV-TK-094` | Document script usage, required environment variables and how to add new geographic bounding boxes | DEV1 | SRV-TK-092 | `infra/SRV-TK-094-poi-scripts-docs` |

---

### SRV-EP-08 · AMI images and documentation

#### SRV-BL-21 · AMI creation

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-095` | Create AMI of Supabase instance once fully configured and tested (includes Docker, Supabase stack, internal SSL) | DEV1 | SRV-TK-018, SRV-TK-056 | `infra/SRV-TK-095-ami-supabase` |
| `SRV-TK-096` | Create AMI of Dashboard instance (PHP, Nginx, SSL, deploy user configured) | DEV1 | SRV-TK-062 | `infra/SRV-TK-096-ami-dashboard` |
| `SRV-TK-097` | Create AMI of Frontend instance (Node.js, PM2, Nginx, SSL, deploy user configured) | DEV1 | SRV-TK-068 | `infra/SRV-TK-097-ami-frontend` |
| `SRV-TK-098` | Tag all AMIs with version, date and description to facilitate replication | DEV1 | SRV-TK-095-097 | `infra/SRV-TK-098-ami-tagging` |

#### SRV-BL-22 · Operational documentation

| Code | Task | Assigned | Depends on | Branch |
|------|------|----------|------------|--------|
| `SRV-TK-099` | Write network architecture diagram (VPC, subnets, SGs, instances, data flows) | DEV2 | SRV-TK-014 | `infra/SRV-TK-099-architecture-diagram` |
| `SRV-TK-100` | Write Dashboard deploy runbook: SSH steps, run `deploy-dashboard.sh`, verification checklist | DEV2 | SRV-TK-062 | `infra/SRV-TK-100-runbook-deploy-dashboard` |
| `SRV-TK-101` | Write Frontend deploy runbook: SSH steps, run `deploy-frontend.sh`, verification checklist | DEV2 | SRV-TK-068 | `infra/SRV-TK-101-runbook-deploy-frontend` |
| `SRV-TK-102` | Write restore-from-backup runbook (DB + Storage from S3) | DEV2 | SRV-TK-079 | `infra/SRV-TK-102-runbook-restore` |
| `SRV-TK-103` | Secure credentials document: IPs, ports, keys, environment variables (store in secrets manager) | DEV1 | SRV-TK-098 | `infra/SRV-TK-103-credentials-doc` |

---

## 5. Task summary by developer

| | DEV1 | DEV2 |
|---|---|---|
| **Total tasks** | 52 | 51 |
| **Main EPICs** | AWS infrastructure, SSL, Frontend deploy, POI scripts, AMIs | Dashboard software, DB + RLS, Instance security, Backups, Documentation |
| **First tasks** | SRV-TK-001 (VPC) | SRV-TK-009 (Dashboard EC2) |
| **Can start in parallel** | ✅ From day 1 | ✅ From day 1 |

> **Critical dependency:** SRV-TK-044 to SRV-TK-056 (DB initialisation and RLS) depend on SRV-TK-017 (Supabase Docker running). DEV2 can write the RLS policies locally in advance while DEV1 completes the Supabase installation.
