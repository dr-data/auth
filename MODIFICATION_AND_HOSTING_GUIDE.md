# Hack Club Auth Modification & Hosting Guide

This guide details how to modify the Hack Club Auth codebase to remove Slack integration, rebrand the application, adapt it for LMS use, and deploy it to Zeabur or AWS Lightsail.

## 1. Remove Slack Integration

The Slack integration is built into the `Identity` model and various controllers. To "remove" it without causing immediate errors, we will hide the entry points and disable the logic.

### A. Environment Variables
You can stop providing these variables, but the app might complain on boot if they are referenced in initializers.
- `SLACK_CLIENT_ID`
- `SLACK_CLIENT_SECRET`
- `SLACK_BOT_TOKEN`

### B. Code Changes
1.  **Disable Slack Initializer:**
    -   File: `config/initializers/slack.rb`
    -   Action: Comment out the content or delete the file.

2.  **Remove "Join with Slack" Buttons:**
    -   File: `app/views/identities/new.html.erb` (and likely `app/views/onboardings/`)
    -   Action: Search for "Slack" and remove the link/button triggering `slack_join_path` or `link_slack_account_path`.

3.  **Disable Routes:**
    -   File: `config/routes.rb`
    -   Action: Comment out or remove:
        ```ruby
        namespace :slack do ... end
        get "/slack/link", ...
        get "/slack/callback", ...
        get "/slack", to: "identities#new", ... # slack_join
        ```

4.  **Modify Identity Model (Optional Cleanup):**
    -   File: `app/models/identity.rb`
    -   Action: You can leave the `slack_id` column in the database (it allows nulls), but you should remove validations if you delete the code.
    -   Remove `validates :slack_id, ...` if you want to be thorough.

## 2. Rebranding

### A. Text & Strings
Most user-facing text is in the Views and Locales.

1.  **Locales (Emails & Messages):**
    -   File: `config/locales/en.yml`
    -   Action: Search for "Hack Club" and replace with your LMS/Organization name.
    -   Keys to watch: `signature`, `brand`, `email_help`.

2.  **Views (HTML):**
    -   Files:
        -   `app/views/layouts/application.html.erb` (Title tag)
        -   `app/views/layouts/mailer.html.erb` (Email footer)
        -   `app/views/onboardings/welcome.html.erb` (Welcome text)
    -   Action: Replace "Hack Club" with your brand.

### B. Images
1.  **Favicon & Logos:**
    -   Path: `public/`
    -   Files: `hc-square.png`, `icon.png`, `icon.svg`.
    -   Action: Replace these files with your own assets of the same name to avoid changing code, or upload new ones and update `app/views/layouts/application.html.erb` to point to them.

## 3. LMS & Roles Adaptation

**Current Status:** This is an Auth Provider (IdP). It stores *Users*, not *Classes*.

### Strategy A: The "Proper" Way (External LMS)
Use this app *strictly* for logging in.
1.  **Admin:** Create a "Program" (OAuth App) in this system called "My Classroom LMS".
2.  **LMS App:** Build your LMS (Laravel, Node, Rails, etc.) separately.
3.  **Roles:** Define "Teacher" and "Student" inside your LMS app. When a user logs in via this Auth system, you get their email/ID. You assign them a role in your LMS database.

### Strategy B: Modifying This Codebase (Not Recommended)
If you must build the LMS *inside* this app:
1.  **Create Models:**
    ```bash
    rails g model Classroom name:string subject:string
    rails g model Enrollment identity:references classroom:references role:string
    ```
2.  **Add Logic:**
    -   In `app/models/identity.rb`: `has_many :enrollments`, `has_many :classrooms, through: :enrollments`.
    -   Add `enum role: { student: 0, teacher: 1 }` to the Enrollment model.
    -   Use `Pundit` policies (`app/policies/`) to restrict access based on these enrollments.

## 4. Hosting Guide

### Option A: Zeabur (Container-based)
Zeabur is excellent for this because it handles the "Service" (Docker) and "Database" (Postgres/Redis) easily.

1.  **Prerequisites:**
    -   Zeabur Account.
    -   GitHub Repository with your modified code.

2.  **Services Setup:**
    -   **PostgreSQL:** Create a PostgreSQL service in Zeabur.
    -   **Redis:** Create a Redis service in Zeabur.

3.  **Deploy App:**
    -   Create a new Service -> From Git. Select your repo.
    -   Zeabur should auto-detect the `Dockerfile`.

4.  **Configuration (Environment Variables):**
    -   `DATABASE_URL`: `postgres://user:pass@host:port/db_name` (Internal Zeabur URL).
    -   `REDIS_URL`: `redis://:pass@host:port` (Internal Zeabur URL).
    -   `RAILS_MASTER_KEY`: Content of `config/master.key`.
    -   `SECRET_KEY_BASE`: Generate one with `openssl rand -hex 64`.
    -   `RAILS_ENV`: `production`
    -   `RAILS_SERVE_STATIC_FILES`: `true`
    -   **Storage:**
        -   By default, it expects S3 (Cloudflare R2).
        -   *Minimal Config:* To use local disk (WARNING: Data vanishes on redeploy in Zeabur unless you mount a volume), set `ACTIVE_STORAGE_SERVICE=local`.
        -   *Better Config:* Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET` pointing to an S3 bucket (or R2).

### Option B: AWS Lightsail (Docker)
1.  **Create Instance:**
    -   Choose "OS Only" -> "Ubuntu".
    -   Size: At least 2GB RAM (Rails is heavy).

2.  **Install Docker:**
    ```bash
    curl -fsSL https://get.docker.com | sh
    ```

3.  **Database & Redis:**
    -   *Easier:* Use Lightsail Managed Database (Postgres) and create a separate Redis instance (or run Redis in docker on the same box).
    -   *Cheaper:* Run Postgres and Redis in Docker containers on the same instance using `docker-compose`.

4.  **Deployment (Docker Compose):**
    -   Create `docker-compose.prod.yml`:
        ```yaml
        version: '3'
        services:
          web:
            build: .
            ports:
              - "80:80"
            env_file: .env.production
            depends_on:
              - db
              - redis
          db:
            image: postgres:15
            volumes:
              - postgres_data:/var/lib/postgresql/data
            environment:
              POSTGRES_PASSWORD: your_secure_password
          redis:
            image: redis:7
        volumes:
          postgres_data:
        ```
    -   Run `docker compose -f docker-compose.prod.yml up -d`.

### Minimal Config Summary (Storage)
To run without S3/Cloudflare R2, you must update `config/storage.yml`.
Ensure the `production` key points to `local` or `encrypted_local_disk`.
**Warning:** In Docker (Zeabur/Lightsail), "local" storage is lost when the container restarts unless you explicitly map a Volume (like `volumes: - ./storage:/rails/storage`).
