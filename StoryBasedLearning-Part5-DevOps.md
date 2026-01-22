# The Journey of Raj: Part 5 - DevOps & Deployment

*Continuing Raj's journey from Junior to Senior Developer*

---

## Previously...

Raj has mastered code quality, design patterns, testing, and system design. ShopEasy's codebase is clean and scalable. But getting code from his laptop to production? That's still a nightmare.

---

# Prologue: Deployment Day Chaos

## Month 15 at ShopEasy

It's Friday afternoon. Raj merges his feature branch to main.

> **Raj:** "Done! Feature's merged. Can someone deploy it?"

> **DevOps Engineer Vikram:** "I'm in a meeting. Just SSH into the server and run the deploy script."

Raj SSHs into the production server:

```bash
ssh raj@shopeasy-prod-1
cd /var/www/shopeasy
git pull origin main
npm install
npm run build
pm2 restart all
```

**5 minutes later:**

```
Alert: Production is DOWN
Error: Cannot find module 'new-dependency'
```

Raj forgot to run `npm install` on the second server. ShopEasy has 3 production servers, and he only updated one.

**30 minutes of chaos later**, the site is back up. But the CEO is not happy.

> **CTO:** "We can't have manual deployments anymore. Every deployment is a risk. We need automation."

> **Arjun:** "Raj, it's time to learn DevOps. The art of getting code from your laptop to production safely, automatically, and repeatedly."

---

# Part 1: Advanced Git

*"Managing code changes like a professional"*

---

## Chapter 1: The Branching Mess

Raj looks at ShopEasy's Git history:

```
* fix
* update
* WIP
* asdfgh
* final
* final-final
* fix bug
* Merge branch 'main' of github.com/shopeasy/app
* another fix
* test
```

> **Arjun:** "This is chaos. Nobody knows what these commits do. No clear branching strategy. Let's fix this."

---

## Chapter 2: Git Branching Strategies

### GitHub Flow (Recommended for Most Teams)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        GITHUB FLOW                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Simple, effective, works for continuous deployment                 │
│                                                                      │
│  main ─────●─────●─────●─────●─────●─────●─────●─────▶              │
│            │           ▲     │           ▲                          │
│            │           │     │           │                          │
│            ▼           │     ▼           │                          │
│  feature/  ●───●───●───┘     ●───●───●───┘                          │
│  cart-v2                     fix/payment-bug                        │
│                                                                      │
│  RULES:                                                             │
│  1. main is always deployable                                       │
│  2. Create feature branch from main                                 │
│  3. Commit to feature branch                                        │
│  4. Open Pull Request                                               │
│  5. Review, discuss, test                                           │
│  6. Merge to main                                                   │
│  7. Deploy immediately                                              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Git Flow (For Scheduled Releases)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GIT FLOW                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  More complex, good for scheduled releases (mobile apps, etc.)      │
│                                                                      │
│  main     ─────●───────────────────●───────────────────●────▶       │
│                ▲                   ▲                   ▲            │
│                │                   │                   │            │
│  release/ ─────┼───────●───●───●───┘                   │            │
│  v2.0          │       ▲                               │            │
│                │       │                               │            │
│  develop ──●───●───●───●───●───●───●───●───●───●───●───┘            │
│            │       ▲       ▲       │       ▲                        │
│            ▼       │       │       ▼       │                        │
│  feature/  ●───●───┘       │       ●───●───┘                        │
│  new-ui                    │                                         │
│                            │                                         │
│  hotfix/  ─────────────────●                                        │
│  critical                                                            │
│                                                                      │
│  BRANCHES:                                                          │
│  • main: Production code                                            │
│  • develop: Integration branch                                      │
│  • feature/*: New features                                          │
│  • release/*: Release preparation                                   │
│  • hotfix/*: Emergency production fixes                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### ShopEasy's Choice: GitHub Flow

```bash
# Branch naming conventions at ShopEasy

feature/add-wishlist           # New feature
feature/SHOP-123-cart-redesign # With ticket number
fix/payment-timeout            # Bug fix
fix/SHOP-456-checkout-crash    # Bug fix with ticket
refactor/order-service         # Code improvement
docs/api-documentation         # Documentation
test/increase-coverage         # Adding tests
chore/upgrade-dependencies     # Maintenance
```

---

## Chapter 3: Writing Good Commit Messages

### The Problem

```bash
git log --oneline

a1b2c3d fix
b2c3d4e update
c3d4e5f WIP
d4e5f6g asdfgh
e5f6g7h done
f6g7h8i final
```

What did these commits change? Nobody knows without reading the code.

### The Solution: Conventional Commits

```
┌─────────────────────────────────────────────────────────────────────┐
│                    COMMIT MESSAGE FORMAT                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  <type>(<scope>): <subject>                                         │
│                                                                      │
│  <body>                                                             │
│                                                                      │
│  <footer>                                                           │
│                                                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  TYPES:                                                             │
│  feat:     New feature                                              │
│  fix:      Bug fix                                                  │
│  docs:     Documentation only                                       │
│  style:    Formatting (no code change)                              │
│  refactor: Code change that neither fixes bug nor adds feature      │
│  test:     Adding tests                                             │
│  chore:    Maintenance, dependencies                                │
│  perf:     Performance improvement                                  │
│  ci:       CI/CD changes                                            │
│                                                                      │
│  SCOPE (optional): Component affected                               │
│  cart, auth, payment, api, ui                                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Good Commit Examples

```bash
# Feature
feat(cart): add quantity selector to cart items

Allow users to change item quantity directly in the cart
instead of removing and re-adding items.

Closes #234

# Bug fix
fix(payment): handle timeout errors from Razorpay

Previously, payment timeout errors were not caught, causing
the checkout to hang indefinitely. Now shows user-friendly
error message and allows retry.

Fixes #567

# Refactor
refactor(order): extract pricing logic to PriceCalculator

Moved all price calculation logic from OrderService to
dedicated PriceCalculator class for better testability
and reusability.

# Performance
perf(products): add database index for category queries

Added composite index on (category_id, created_at) to
speed up product listing queries. Query time reduced
from 2.3s to 45ms.

# Chore
chore(deps): upgrade Next.js to 14.0.0

- Updated Next.js from 13.5.0 to 14.0.0
- Updated related dependencies
- Fixed breaking changes in app router

# Documentation
docs(api): add authentication examples to README

Added curl examples for login, register, and token
refresh endpoints.
```

### Commit Message Rules

```
┌─────────────────────────────────────────────────────────────────────┐
│                    COMMIT MESSAGE RULES                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  SUBJECT LINE:                                                      │
│  • Max 50 characters                                                │
│  • Imperative mood: "add" not "added" or "adds"                     │
│  • No period at the end                                             │
│  • Capitalize first letter after type                               │
│                                                                      │
│  BODY (optional):                                                   │
│  • Blank line between subject and body                              │
│  • Wrap at 72 characters                                            │
│  • Explain WHAT and WHY, not HOW                                    │
│                                                                      │
│  FOOTER (optional):                                                 │
│  • Reference issues: "Fixes #123", "Closes #456"                    │
│  • Breaking changes: "BREAKING CHANGE: description"                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 4: Git Rebase - Keeping History Clean

### The Problem: Merge Commits Everywhere

```bash
# Messy history with merge commits
git log --oneline --graph

*   a1b2c3d Merge branch 'main' into feature/cart
|\
| * b2c3d4e fix: typo in readme
* | c3d4e5f feat: add cart item
* | d4e5f6g WIP
|/
*   e5f6g7h Merge branch 'main' into feature/cart
|\
| * f6g7h8i chore: update deps
* | g7h8i9j feat: cart page
|/
* h8i9j0k initial commit
```

### The Solution: Rebase

```bash
# Instead of merging main into your branch, rebase onto main

# You're on feature/cart
git fetch origin
git rebase origin/main

# Your commits are "replayed" on top of the latest main
# Result: Linear history, no merge commits
```

```
BEFORE REBASE:
                    feature/cart
                    ▼
main:    A───B───C
              \
feature:       D───E───F

AFTER REBASE:
                            feature/cart
                            ▼
main:    A───B───C
                  \
feature:           D'──E'──F'

Your commits (D, E, F) are replayed as new commits (D', E', F')
on top of the latest main (C)
```

### Interactive Rebase - Cleaning Up Before PR

```bash
# Before creating a PR, clean up your commits
git rebase -i HEAD~5  # Rebase last 5 commits

# Opens editor with:
pick a1b2c3d feat: start cart feature
pick b2c3d4e WIP
pick c3d4e5f fix typo
pick d4e5f6g WIP more stuff
pick e5f6g7h feat: complete cart feature

# Change to:
pick a1b2c3d feat: start cart feature
squash b2c3d4e WIP
squash c3d4e5f fix typo
squash d4e5f6g WIP more stuff
squash e5f6g7h feat: complete cart feature

# Result: All 5 commits squashed into 1 clean commit
```

### Rebase Commands

```
┌─────────────────────────────────────────────────────────────────────┐
│                    INTERACTIVE REBASE COMMANDS                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  pick   (p)  - Use commit as-is                                     │
│  reword (r)  - Use commit, but edit message                         │
│  edit   (e)  - Use commit, but stop for amending                    │
│  squash (s)  - Meld into previous commit                            │
│  fixup  (f)  - Like squash, but discard commit message              │
│  drop   (d)  - Remove commit                                        │
│                                                                      │
│  EXAMPLE: Squash last 3 commits into 1                              │
│  ─────────────────────────────────────                              │
│  pick   abc123 feat: add cart                                       │
│  squash def456 fix: cart bug                                        │
│  squash ghi789 style: format cart                                   │
│                                                                      │
│  Result: Single commit with combined changes                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 5: Cherry-Pick - Selective Commits

### The Scenario

A critical bug was fixed in a feature branch, but the feature isn't ready yet. You need just that bug fix in production.

```bash
# The feature branch has:
# abc123 - feat: new payment UI (not ready)
# def456 - fix: critical payment bug (need this!)
# ghi789 - feat: payment animations (not ready)

# Cherry-pick just the bug fix to main
git checkout main
git cherry-pick def456

# Now main has the bug fix, feature branch continues independently
```

### Cherry-Pick Workflow

```
BEFORE:
main:     A───B───C
                   \
feature:            D───E───F
                        ↑
                    Bug fix (E)

AFTER cherry-pick:
main:     A───B───C───E'
                   \
feature:            D───E───F

The bug fix (E) is copied to main as E'
Feature branch continues with all commits
```

---

## Chapter 6: Git Stash - Saving Work Temporarily

### The Scenario

Raj is working on a feature when an urgent bug comes in. He needs to switch branches but doesn't want to commit half-done work.

```bash
# Save current work
git stash save "WIP: cart feature"

# Switch to fix the bug
git checkout main
git checkout -b fix/urgent-bug
# ... fix the bug ...
git commit -m "fix: critical bug"
git push

# Go back to feature and restore work
git checkout feature/cart
git stash pop

# Continue where you left off!
```

### Stash Commands

```bash
# Save with message
git stash save "description of work"

# List all stashes
git stash list
# stash@{0}: On feature/cart: WIP cart feature
# stash@{1}: On main: testing something

# Apply most recent stash (keep in stash list)
git stash apply

# Apply and remove from stash list
git stash pop

# Apply specific stash
git stash apply stash@{1}

# View stash contents
git stash show -p stash@{0}

# Delete a stash
git stash drop stash@{0}

# Delete all stashes
git stash clear
```

---

# Part 2: CI/CD with GitHub Actions

*"Automate everything"*

---

## Chapter 7: What is CI/CD?

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CI/CD PIPELINE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  CI (Continuous Integration)                                        │
│  ───────────────────────────                                        │
│  Automatically build and test code when pushed                      │
│                                                                      │
│  Developer                                                          │
│     │                                                                │
│     ▼                                                                │
│  git push ───▶ GitHub ───▶ Build ───▶ Test ───▶ ✓ or ✗             │
│                                                                      │
│                                                                      │
│  CD (Continuous Deployment)                                         │
│  ──────────────────────────                                         │
│  Automatically deploy when tests pass                               │
│                                                                      │
│  Tests Pass                                                          │
│     │                                                                │
│     ▼                                                                │
│  Deploy to ───▶ Deploy to ───▶ Deploy to                            │
│  Staging        QA             Production                           │
│                                                                      │
│                                                                      │
│  FULL PIPELINE:                                                     │
│  ──────────────                                                     │
│                                                                      │
│  Push ─▶ Build ─▶ Lint ─▶ Test ─▶ Deploy Staging ─▶ Deploy Prod    │
│                              │              │                │       │
│                              │              │                │       │
│                              ▼              ▼                ▼       │
│                          Unit Tests    E2E Tests      Manual        │
│                          Integration               Approval (opt)   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 8: GitHub Actions Basics

### Workflow Structure

```yaml
# .github/workflows/ci.yml

name: CI Pipeline                    # Name shown in GitHub UI

on:                                  # When to run
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:                                 # Global environment variables
  NODE_VERSION: '20'

jobs:                                # Jobs to run
  build:                             # Job name
    runs-on: ubuntu-latest           # Machine to run on

    steps:                           # Steps in the job
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run build
        run: npm run build
```

---

## Chapter 9: Complete CI Pipeline for ShopEasy

```yaml
# .github/workflows/ci.yml

name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  NODE_VERSION: '20'
  DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db

jobs:
  # ==========================================
  # JOB 1: Lint and Type Check
  # ==========================================
  lint:
    name: Lint & Type Check
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run TypeScript type check
        run: npm run type-check

  # ==========================================
  # JOB 2: Unit Tests
  # ==========================================
  unit-tests:
    name: Unit Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm run test:unit -- --coverage

      - name: Upload coverage report
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info
          fail_ci_if_error: true

  # ==========================================
  # JOB 3: Integration Tests
  # ==========================================
  integration-tests:
    name: Integration Tests
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run database migrations
        run: npm run db:migrate
        env:
          DATABASE_URL: ${{ env.DATABASE_URL }}

      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: ${{ env.DATABASE_URL }}
          REDIS_URL: redis://localhost:6379

  # ==========================================
  # JOB 4: E2E Tests
  # ==========================================
  e2e-tests:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: [lint, unit-tests]  # Only run if lint and unit tests pass

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Build application
        run: npm run build

      - name: Run E2E tests
        run: npm run test:e2e

      - name: Upload test artifacts
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7

  # ==========================================
  # JOB 5: Build Docker Image
  # ==========================================
  build-image:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: [lint, unit-tests, integration-tests]

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: false
          tags: shopeasy:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ==========================================
  # JOB 6: Security Scan
  # ==========================================
  security:
    name: Security Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run npm audit
        run: npm audit --audit-level=high

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

---

## Chapter 10: CD - Continuous Deployment

```yaml
# .github/workflows/deploy.yml

name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:  # Allow manual trigger

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ==========================================
  # JOB 1: Build and Push Docker Image
  # ==========================================
  build-and-push:
    name: Build & Push Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

  # ==========================================
  # JOB 2: Deploy to Staging
  # ==========================================
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: build-and-push
    environment:
      name: staging
      url: https://staging.shopeasy.com

    steps:
      - name: Deploy to staging server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.STAGING_SSH_KEY }}
          script: |
            cd /opt/shopeasy
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
            docker compose -f docker-compose.staging.yml up -d
            docker image prune -f

      - name: Run smoke tests
        run: |
          sleep 30  # Wait for deployment
          curl -f https://staging.shopeasy.com/health || exit 1

      - name: Notify Slack
        if: always()
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Staging deployment ${{ job.status }}'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}

  # ==========================================
  # JOB 3: Deploy to Production
  # ==========================================
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment:
      name: production
      url: https://shopeasy.com

    steps:
      - name: Deploy to production
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            cd /opt/shopeasy

            # Blue-green deployment
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

            # Start new containers
            docker compose -f docker-compose.prod.yml up -d --scale app=4

            # Health check
            sleep 30
            curl -f http://localhost:3000/health || exit 1

            # Clean up old images
            docker image prune -f

      - name: Verify deployment
        run: |
          curl -f https://shopeasy.com/health || exit 1
          curl -f https://shopeasy.com/api/v1/health || exit 1

      - name: Notify team
        if: always()
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          fields: repo,message,commit,author,action,eventName,workflow
          text: 'Production deployment ${{ job.status }}'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Chapter 11: GitHub Actions Best Practices

```yaml
# .github/workflows/pr-checks.yml

name: PR Checks

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  # Automatically label PRs based on files changed
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/labeler@v4
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}

  # Check PR title follows conventional commits
  pr-title:
    runs-on: ubuntu-latest
    steps:
      - uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            docs
            style
            refactor
            perf
            test
            chore
            ci

  # Check for large files
  file-size:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check file sizes
        run: |
          # Fail if any file is larger than 5MB
          find . -type f -size +5M -not -path "./.git/*" | while read file; do
            echo "Error: $file is larger than 5MB"
            exit 1
          done

  # Dependency review
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/dependency-review-action@v3
        with:
          fail-on-severity: high
```

```yaml
# .github/labeler.yml

# Auto-label PRs based on files changed
frontend:
  - 'src/components/**'
  - 'src/pages/**'
  - '*.css'
  - '*.scss'

backend:
  - 'src/api/**'
  - 'src/services/**'
  - 'src/repositories/**'

database:
  - 'prisma/**'
  - 'migrations/**'

tests:
  - '**/*.test.ts'
  - '**/*.spec.ts'
  - 'e2e/**'

documentation:
  - '*.md'
  - 'docs/**'

ci:
  - '.github/**'
  - 'Dockerfile'
  - 'docker-compose*.yml'
```

---

# Part 3: Docker

*"Package your app with everything it needs"*

---

## Chapter 12: The "Works on My Machine" Problem

### The Scenario

```
Raj:     "The build works fine on my machine!"
Vikram:  "It fails in production."
Raj:     "What Node version are you running?"
Vikram:  "14"
Raj:     "I'm on 20..."
Vikram:  "What about npm packages?"
Raj:     "Latest versions..."
Vikram:  "We have older versions locked..."
```

> **Arjun:** "Docker solves this. You package your app with the exact environment it needs - same Node version, same dependencies, same everything. If it works in Docker, it works everywhere."

---

## Chapter 13: Docker Fundamentals

### What is Docker?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TRADITIONAL vs DOCKER                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  TRADITIONAL DEPLOYMENT:                                            │
│  ───────────────────────                                            │
│                                                                      │
│  ┌─────────────────────────────────────────┐                        │
│  │              Your Server                 │                        │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ │                        │
│  │  │  App 1   │ │  App 2   │ │  App 3   │ │                        │
│  │  │ Node 14  │ │ Node 18  │ │ Node 20  │ │  Version conflicts!    │
│  │  │ npm 6    │ │ npm 8    │ │ npm 10   │ │                        │
│  │  └──────────┘ └──────────┘ └──────────┘ │                        │
│  │  ┌─────────────────────────────────────┐ │                        │
│  │  │     Operating System (Ubuntu)       │ │                        │
│  │  └─────────────────────────────────────┘ │                        │
│  └─────────────────────────────────────────┘                        │
│                                                                      │
│                                                                      │
│  DOCKER DEPLOYMENT:                                                 │
│  ──────────────────                                                 │
│                                                                      │
│  ┌─────────────────────────────────────────┐                        │
│  │              Your Server                 │                        │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ │                        │
│  │  │Container1│ │Container2│ │Container3│ │                        │
│  │  │  App 1   │ │  App 2   │ │  App 3   │ │                        │
│  │  │ Node 14  │ │ Node 18  │ │ Node 20  │ │  Each isolated!       │
│  │  │ npm 6    │ │ npm 8    │ │ npm 10   │ │                        │
│  │  │ Own libs │ │ Own libs │ │ Own libs │ │                        │
│  │  └──────────┘ └──────────┘ └──────────┘ │                        │
│  │  ┌─────────────────────────────────────┐ │                        │
│  │  │          Docker Engine              │ │                        │
│  │  └─────────────────────────────────────┘ │                        │
│  │  ┌─────────────────────────────────────┐ │                        │
│  │  │     Operating System (Ubuntu)       │ │                        │
│  │  └─────────────────────────────────────┘ │                        │
│  └─────────────────────────────────────────┘                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Docker Terminology

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DOCKER CONCEPTS                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  IMAGE                                                              │
│  ─────                                                              │
│  A template/blueprint. Like a class in OOP.                         │
│  Contains: OS, runtime, dependencies, your code                     │
│  Example: "Node.js 20 + your app code + npm packages"               │
│                                                                      │
│  CONTAINER                                                          │
│  ─────────                                                          │
│  A running instance of an image. Like an object in OOP.             │
│  You can run multiple containers from one image.                    │
│  Containers are isolated from each other.                           │
│                                                                      │
│  DOCKERFILE                                                         │
│  ──────────                                                         │
│  Instructions to build an image. Like a recipe.                     │
│  Defines what goes into the image.                                  │
│                                                                      │
│  DOCKER COMPOSE                                                     │
│  ──────────────                                                     │
│  Tool to run multiple containers together.                          │
│  Example: App + Database + Redis in one command.                    │
│                                                                      │
│  REGISTRY                                                           │
│  ────────                                                           │
│  Storage for images. Like npm for packages.                         │
│  Docker Hub, GitHub Container Registry, AWS ECR.                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 14: Writing a Dockerfile

### Basic Dockerfile

```dockerfile
# Dockerfile

# Stage 1: Base image with Node.js
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files first (for better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Expose port
EXPOSE 3000

# Start command
CMD ["npm", "start"]
```

### Production-Optimized Dockerfile (Multi-stage)

```dockerfile
# Dockerfile

# ==========================================
# Stage 1: Dependencies
# ==========================================
FROM node:20-alpine AS deps

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ALL dependencies (including devDependencies for build)
RUN npm ci

# ==========================================
# Stage 2: Builder
# ==========================================
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependencies from deps stage
COPY --from=deps /app/node_modules ./node_modules

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Remove devDependencies
RUN npm prune --production

# ==========================================
# Stage 3: Runner (Production)
# ==========================================
FROM node:20-alpine AS runner

WORKDIR /app

# Create non-root user for security
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 appuser

# Copy only what's needed for production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

# Set ownership
RUN chown -R appuser:nodejs /app

# Switch to non-root user
USER appuser

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

# Start command
CMD ["node", "dist/main.js"]
```

### Dockerfile Best Practices

```dockerfile
# .dockerignore - Files to exclude from build context

node_modules
npm-debug.log
dist
.git
.gitignore
.env
.env.*
*.md
.vscode
.idea
coverage
.nyc_output
*.log
Dockerfile
docker-compose*.yml
```

```
┌─────────────────────────────────────────────────────────────────────┐
│                  DOCKERFILE BEST PRACTICES                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. USE SPECIFIC BASE IMAGE TAGS                                    │
│     Bad:  FROM node:latest                                          │
│     Good: FROM node:20-alpine                                       │
│                                                                      │
│  2. USE MULTI-STAGE BUILDS                                          │
│     Smaller final image, no build tools in production               │
│                                                                      │
│  3. ORDER LAYERS BY CHANGE FREQUENCY                                │
│     Least changing first (OS, deps) → Most changing last (code)     │
│     Better cache utilization                                        │
│                                                                      │
│  4. USE .dockerignore                                               │
│     Don't copy node_modules, .git, etc.                             │
│                                                                      │
│  5. RUN AS NON-ROOT USER                                            │
│     Security best practice                                          │
│                                                                      │
│  6. USE npm ci INSTEAD OF npm install                               │
│     Faster, more reliable, uses package-lock.json                   │
│                                                                      │
│  7. ADD HEALTH CHECKS                                               │
│     Let orchestrators know if container is healthy                  │
│                                                                      │
│  8. SET NODE_ENV=production                                         │
│     Optimizes Node.js for production                                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 15: Docker Compose - Local Development

```yaml
# docker-compose.yml

version: '3.8'

services:
  # ==========================================
  # Application
  # ==========================================
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: builder  # Use builder stage for development
    ports:
      - "3000:3000"
    volumes:
      # Mount source code for hot reload
      - .:/app
      - /app/node_modules  # Exclude node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/shopeasy
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: npm run dev

  # ==========================================
  # Database
  # ==========================================
  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=shopeasy
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ==========================================
  # Redis
  # ==========================================
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ==========================================
  # Adminer (Database GUI)
  # ==========================================
  adminer:
    image: adminer
    ports:
      - "8080:8080"
    depends_on:
      - db

  # ==========================================
  # Redis Commander (Redis GUI)
  # ==========================================
  redis-commander:
    image: rediscommander/redis-commander
    ports:
      - "8081:8081"
    environment:
      - REDIS_HOSTS=local:redis:6379
    depends_on:
      - redis

volumes:
  postgres_data:
  redis_data:
```

### Docker Compose Commands

```bash
# Start all services
docker compose up

# Start in background
docker compose up -d

# Start specific service
docker compose up app

# View logs
docker compose logs -f app

# Stop all services
docker compose down

# Stop and remove volumes (fresh start)
docker compose down -v

# Rebuild images
docker compose build

# Rebuild and start
docker compose up --build

# Execute command in running container
docker compose exec app npm run db:migrate

# Run one-off command
docker compose run --rm app npm test
```

---

## Chapter 16: Production Docker Compose

```yaml
# docker-compose.prod.yml

version: '3.8'

services:
  app:
    image: ghcr.io/shopeasy/app:latest
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - JWT_SECRET=${JWT_SECRET}
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - app
    deploy:
      replicas: 2

  # Production uses managed database (RDS, Cloud SQL)
  # and managed Redis (ElastiCache, Redis Cloud)
```

---

# Part 4: Cloud Deployment & Monitoring

*"Getting your app to users"*

---

## Chapter 17: Cloud Deployment Options

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT OPTIONS                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  PLATFORM AS A SERVICE (PaaS) - Easiest                             │
│  ──────────────────────────────────────                             │
│  • Vercel - Best for Next.js                                        │
│  • Railway - Full-stack apps                                        │
│  • Render - Good all-around                                         │
│  • Heroku - Classic choice                                          │
│  • Fly.io - Global edge deployment                                  │
│                                                                      │
│  Pros: Easy, managed, auto-scaling                                  │
│  Cons: Less control, can be expensive at scale                      │
│                                                                      │
│                                                                      │
│  CONTAINER PLATFORMS - Medium complexity                            │
│  ───────────────────────────────────────                            │
│  • AWS ECS / Fargate                                                │
│  • Google Cloud Run                                                 │
│  • Azure Container Apps                                             │
│  • DigitalOcean App Platform                                        │
│                                                                      │
│  Pros: Docker-based, more control, reasonable pricing               │
│  Cons: More setup required                                          │
│                                                                      │
│                                                                      │
│  KUBERNETES - Most complex                                          │
│  ────────────────────────                                           │
│  • AWS EKS                                                          │
│  • Google GKE                                                       │
│  • Azure AKS                                                        │
│  • Self-managed K8s                                                 │
│                                                                      │
│  Pros: Maximum control, industry standard                           │
│  Cons: Complex, needs dedicated DevOps                              │
│                                                                      │
│                                                                      │
│  FOR SHOPEASY: Start with Railway/Render, move to ECS as you grow  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Chapter 18: Deploying to Railway

### Setup

```yaml
# railway.toml

[build]
builder = "dockerfile"
dockerfilePath = "Dockerfile"

[deploy]
healthcheckPath = "/health"
healthcheckTimeout = 100
restartPolicyType = "on_failure"
restartPolicyMaxRetries = 3
```

### GitHub Actions for Railway

```yaml
# .github/workflows/deploy-railway.yml

name: Deploy to Railway

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install Railway CLI
        run: npm install -g @railway/cli

      - name: Deploy to Railway
        run: railway up --service shopeasy-api
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

---

## Chapter 19: Environment Variables Management

### The Problem

```typescript
// NEVER do this - secrets in code!
const database = {
  host: 'prod-db.shopeasy.com',
  password: 'super_secret_password'  // 😱
};
```

### The Solution

```bash
# .env.example (commit this - template)
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-here
RAZORPAY_KEY=your-key-here
RAZORPAY_SECRET=your-secret-here

# .env.local (never commit - local development)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/shopeasy_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=dev-secret-not-for-production
RAZORPAY_KEY=rzp_test_xxxxx
RAZORPAY_SECRET=xxxxx
```

```typescript
// src/config/env.ts

import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.string().default('3000'),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  JWT_EXPIRES_IN: z.string().default('7d'),

  // Payment
  RAZORPAY_KEY: z.string(),
  RAZORPAY_SECRET: z.string(),

  // Email
  SENDGRID_API_KEY: z.string().optional(),
  FROM_EMAIL: z.string().email().default('noreply@shopeasy.com'),

  // Monitoring
  SENTRY_DSN: z.string().url().optional(),
});

// Validate environment variables at startup
const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error('❌ Invalid environment variables:');
  console.error(parsed.error.format());
  process.exit(1);
}

export const env = parsed.data;
```

### Secrets in CI/CD

```yaml
# GitHub Actions - use secrets
jobs:
  deploy:
    steps:
      - name: Deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          RAZORPAY_SECRET: ${{ secrets.RAZORPAY_SECRET }}
        run: |
          # Secrets are masked in logs
          echo "Deploying with database at ${DATABASE_URL}"
```

---

## Chapter 20: Monitoring and Observability

### The Three Pillars

```
┌─────────────────────────────────────────────────────────────────────┐
│                    OBSERVABILITY PILLARS                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. LOGS                                                            │
│     ────                                                            │
│     What happened? Detailed record of events.                       │
│     Tools: Winston, Pino, CloudWatch, Datadog                       │
│                                                                      │
│  2. METRICS                                                         │
│     ───────                                                         │
│     How much? Numbers over time.                                    │
│     Response times, error rates, CPU usage, memory                  │
│     Tools: Prometheus, Grafana, Datadog, CloudWatch                 │
│                                                                      │
│  3. TRACES                                                          │
│     ──────                                                          │
│     How did a request flow through the system?                      │
│     Tools: Jaeger, Zipkin, Datadog APM, New Relic                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Structured Logging

```typescript
// src/utils/logger.ts

import pino from 'pino';
import { env } from '../config/env';

export const logger = pino({
  level: env.NODE_ENV === 'production' ? 'info' : 'debug',
  transport: env.NODE_ENV === 'development'
    ? { target: 'pino-pretty' }
    : undefined,
  base: {
    env: env.NODE_ENV,
    version: process.env.npm_package_version,
  },
});

// Usage
logger.info({ userId: '123', action: 'login' }, 'User logged in');
logger.error({ err, orderId: '456' }, 'Payment failed');
logger.warn({ threshold: 100, current: 95 }, 'Approaching rate limit');
```

### Health Check Endpoint

```typescript
// src/routes/health.ts

import { Router } from 'express';
import { prisma } from '../database';
import { redis } from '../cache';

const router = Router();

router.get('/health', async (req, res) => {
  const health = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    checks: {}
  };

  // Check database
  try {
    await prisma.$queryRaw`SELECT 1`;
    health.checks.database = { status: 'ok' };
  } catch (error) {
    health.status = 'degraded';
    health.checks.database = { status: 'error', message: error.message };
  }

  // Check Redis
  try {
    await redis.ping();
    health.checks.redis = { status: 'ok' };
  } catch (error) {
    health.status = 'degraded';
    health.checks.redis = { status: 'error', message: error.message };
  }

  // Check memory
  const memUsage = process.memoryUsage();
  const memUsedMB = Math.round(memUsage.heapUsed / 1024 / 1024);
  health.checks.memory = {
    status: memUsedMB < 500 ? 'ok' : 'warning',
    usedMB: memUsedMB
  };

  const statusCode = health.status === 'ok' ? 200 : 503;
  res.status(statusCode).json(health);
});

// Detailed health for internal monitoring
router.get('/health/detailed', async (req, res) => {
  // More detailed checks...
});

export default router;
```

### Error Tracking with Sentry

```typescript
// src/utils/sentry.ts

import * as Sentry from '@sentry/node';
import { env } from '../config/env';

export function initSentry() {
  if (!env.SENTRY_DSN) return;

  Sentry.init({
    dsn: env.SENTRY_DSN,
    environment: env.NODE_ENV,
    tracesSampleRate: env.NODE_ENV === 'production' ? 0.1 : 1.0,
    integrations: [
      new Sentry.Integrations.Http({ tracing: true }),
      new Sentry.Integrations.Express({ app }),
      new Sentry.Integrations.Prisma({ client: prisma }),
    ],
  });
}

// Express error handler
export const sentryErrorHandler = Sentry.Handlers.errorHandler({
  shouldHandleError(error) {
    // Capture 4xx and 5xx errors
    return error.status >= 400;
  },
});
```

```typescript
// src/app.ts

import * as Sentry from '@sentry/node';
import { initSentry, sentryErrorHandler } from './utils/sentry';

// Initialize Sentry first
initSentry();

const app = express();

// Sentry request handler must be first
app.use(Sentry.Handlers.requestHandler());
app.use(Sentry.Handlers.tracingHandler());

// Your routes here...

// Sentry error handler before other error handlers
app.use(sentryErrorHandler);

// Your error handler
app.use(errorHandler);
```

### Application Metrics

```typescript
// src/utils/metrics.ts

import client from 'prom-client';

// Create a registry
const register = new client.Registry();

// Add default metrics (CPU, memory, etc.)
client.collectDefaultMetrics({ register });

// Custom metrics
export const httpRequestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 7, 10]
});
register.registerMetric(httpRequestDuration);

export const ordersCreated = new client.Counter({
  name: 'orders_created_total',
  help: 'Total number of orders created',
  labelNames: ['status']
});
register.registerMetric(ordersCreated);

export const activeConnections = new client.Gauge({
  name: 'active_connections',
  help: 'Number of active connections'
});
register.registerMetric(activeConnections);

// Metrics endpoint
export async function metricsEndpoint(req, res) {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
}
```

```typescript
// Middleware to track request duration
app.use((req, res, next) => {
  const start = Date.now();

  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode.toString())
      .observe(duration);
  });

  next();
});

// Metrics endpoint
app.get('/metrics', metricsEndpoint);
```

---

## Chapter 21: DevOps Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                      DEVOPS CHEAT SHEET                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  GIT WORKFLOW                                                       │
│  ────────────                                                       │
│  • Use GitHub Flow (feature branches → PR → main)                   │
│  • Write conventional commits: feat:, fix:, chore:                  │
│  • Use rebase to keep history clean                                 │
│  • Squash commits before merging                                    │
│                                                                      │
│  CI/CD                                                              │
│  ─────                                                              │
│  • Automate everything: lint, test, build, deploy                   │
│  • Use GitHub Actions for CI/CD pipelines                           │
│  • Run tests in parallel for speed                                  │
│  • Deploy to staging first, then production                         │
│                                                                      │
│  DOCKER                                                             │
│  ──────                                                             │
│  • Use multi-stage builds for smaller images                        │
│  • Run as non-root user                                             │
│  • Use Docker Compose for local development                         │
│  • Add health checks                                                │
│                                                                      │
│  MONITORING                                                         │
│  ──────────                                                         │
│  • Structured logging (JSON)                                        │
│  • Health check endpoints                                           │
│  • Error tracking (Sentry)                                          │
│  • Metrics and dashboards (Prometheus/Grafana)                      │
│  • Alerting for critical issues                                     │
│                                                                      │
│  ENVIRONMENTS                                                       │
│  ────────────                                                       │
│  • Never commit secrets                                             │
│  • Use .env files locally                                           │
│  • Use platform secrets for production                              │
│  • Validate env vars at startup                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Epilogue: The Deployment Pipeline

### Month 18 at ShopEasy

Raj pushes code to a feature branch:

```
1. PR opened
   → GitHub Actions runs: lint, type-check, unit tests
   → Codecov reports coverage
   → PR gets reviewed

2. PR approved and merged
   → GitHub Actions runs full test suite
   → Docker image built and pushed
   → Automatic deployment to staging

3. Staging tests pass
   → Automatic deployment to production
   → Health checks verify deployment
   → Slack notification sent

4. If anything fails
   → Automatic rollback
   → Alert sent to on-call engineer
```

No more SSH. No more manual deployments. No more 3 AM emergencies.

> **Arjun:** "You've gone from 'works on my machine' to 'works everywhere, automatically, safely.' That's DevOps."

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DEVOPS COMMANDS                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  GIT                                                                │
│  git checkout -b feature/name      Create branch                    │
│  git rebase origin/main            Update branch                    │
│  git rebase -i HEAD~5              Clean up commits                 │
│  git stash / git stash pop         Save/restore work                │
│  git cherry-pick <commit>          Copy specific commit             │
│                                                                      │
│  DOCKER                                                             │
│  docker build -t app .             Build image                      │
│  docker run -p 3000:3000 app       Run container                    │
│  docker compose up -d              Start all services               │
│  docker compose down -v            Stop and clean up                │
│  docker compose logs -f app        View logs                        │
│                                                                      │
│  DEBUGGING                                                          │
│  docker exec -it <container> sh    Shell into container             │
│  docker logs <container>           View container logs              │
│  docker stats                      Resource usage                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

*Next: Part 6 - Architecture Patterns (Clean Architecture, Microservices, Event-Driven)...*
