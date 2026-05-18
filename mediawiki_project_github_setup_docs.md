# MediaWiki Project GitHub Documentation Pack

## Recommended GitHub Repository Structure

```bash
mediawiki-project/
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── docker-compose.yml
├── LocalSettings.example.php
├── docs/
│   ├── INSTALLATION.md
│   ├── BACKUP_RESTORE.md
│   ├── UPGRADE_GUIDE.md
│   ├── EXTENSIONS.md
│   ├── TROUBLESHOOTING.md
│   └── ARCHITECTURE.md
├── scripts/
│   ├── backup.sh
│   ├── restore.sh
│   └── update.sh
├── extensions/
├── skins/
└── images/
```

---

# README.md

```md
# MediaWiki Infrastructure Project

Professional MediaWiki deployment and infrastructure setup with extensions, skins, backup automation, and production-ready configuration.

## Features

- MediaWiki 1.45 Setup
- Extension Management
- Custom Skins Support
- Backup & Restore Automation
- Docker Support
- Nginx/Apache Configuration
- SSL Integration
- Redis/Memcached Cache Support
- MariaDB/MySQL Database
- Production Deployment Ready

## Tech Stack

| Component | Technology |
|-----------|-------------|
| Wiki Engine | MediaWiki 1.45 |
| Database | MariaDB / MySQL |
| Web Server | Nginx / Apache |
| PHP Version | PHP 8.1+ |
| Cache | Redis / Memcached |
| OS | Ubuntu 22.04 LTS |

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/mediawiki-project.git
cd mediawiki-project
```

### Setup MediaWiki

```bash
composer install
php maintenance/update.php
```

### Permissions

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## Important Extensions

| Extension | Status |
|-----------|--------|
| EmbedVideo | Enabled |
| Widgets | Enabled |
| WikiSEO | Enabled |
| ProofreadPage | Enabled |
| Poem | Enabled |

---

## Backup

```bash
bash scripts/backup.sh
```

---

## Upgrade MediaWiki

```bash
php maintenance/run.php update.php
```

---

## Security Recommendations

- Enable HTTPS
- Restrict SSH Access
- Configure Firewall
- Daily Database Backups
- Disable Anonymous Editing
- Use Strong Admin Passwords

---

## Server Requirements

Minimum:

- 4 CPU
- 8 GB RAM
- 100 GB SSD

Recommended Production:

- 8 CPU
- 16 GB RAM
- NVMe SSD Storage

---

## License

MIT License
```

---

# CONTRIBUTING.md

```md
# Contributing Guidelines

Thank you for contributing to this MediaWiki project.

## Development Workflow

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push branch
5. Create Pull Request

## Branch Naming

```bash
feature/extension-update
bugfix/embedvideo-fix
hotfix/security-patch
```

## Commit Message Format

```bash
feat: add new extension
fix: resolve widget issue
update: mediawiki 1.45 upgrade
```

## Code Standards

- Use meaningful commit messages
- Test before pushing
- Keep documentation updated
- Follow MediaWiki standards
```

---

# CHANGELOG.md

```md
# Changelog

## [1.0.0] - 2026-05-18

### Added

- Initial MediaWiki deployment
- EmbedVideo extension
- WikiSEO support
- Widgets support
- Backup scripts
- Docker support
- Production configuration

### Fixed

- CSS undefined issues
- Extension compatibility fixes
- Redirect configuration issues
```

---

# SECURITY.md

```md
# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.45.x | Yes |
| 1.44.x | No |

## Reporting Security Issues

Please report vulnerabilities privately.

Do not create public GitHub issues for security vulnerabilities.

## Security Best Practices

- Keep MediaWiki updated
- Update extensions regularly
- Enable HTTPS
- Restrict database access
- Monitor server logs
- Use fail2ban
```

---

# docs/INSTALLATION.md

```md
# Installation Guide

## Ubuntu Server Setup

### Update Server

```bash
sudo apt update && sudo apt upgrade -y
```

### Install Required Packages

```bash
sudo apt install nginx mariadb-server php php-fpm php-mysql \
php-xml php-mbstring php-intl php-curl php-zip unzip git -y
```

### Download MediaWiki

```bash
cd /var/www/html
wget https://releases.wikimedia.org/mediawiki/1.45/mediawiki-1.45.0.tar.gz
```

### Extract Files

```bash
tar -xvzf mediawiki-1.45.0.tar.gz
mv mediawiki-1.45.0 wiki
```

### Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/wiki
sudo chmod -R 755 /var/www/html/wiki
```

### Configure Database

```sql
CREATE DATABASE mediawiki;
CREATE USER 'wikiuser'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON mediawiki.* TO 'wikiuser'@'localhost';
FLUSH PRIVILEGES;
```
```

---

# docs/EXTENSIONS.md

```md
# MediaWiki Extensions Setup

## EmbedVideo

```bash
cd extensions
git clone https://github.com/StarCitizenWiki/mediawiki-extensions-EmbedVideo.git EmbedVideo
```

Add to LocalSettings.php:

```php
wfLoadExtension( 'EmbedVideo' );
```

---

## Widgets

```bash
cd extensions
git clone https://gerrit.wikimedia.org/r/mediawiki/extensions/Widgets
```

Add to LocalSettings.php:

```php
wfLoadExtension( 'Widgets' );
```

---

## WikiSEO

```bash
wfLoadExtension( 'WikiSEO' );
```

---

## ProofreadPage

```bash
wfLoadExtension( 'ProofreadPage' );
```
```

---

# docs/TROUBLESHOOTING.md

```md
# Troubleshooting Guide

## Clear MediaWiki Cache

```bash
php maintenance/run.php purgeList.php
php maintenance/run.php rebuildLocalisationCache.php
php maintenance/run.php update.php
```

---

## Fix Permission Issues

```bash
sudo chown -R www-data:www-data /var/www/html/wiki
sudo chmod -R 755 /var/www/html/wiki
```

---

## Restart Services

```bash
sudo systemctl restart nginx
sudo systemctl restart php8.1-fpm
sudo systemctl restart mariadb
```

---

## CSS Not Updating

```bash
php maintenance/run.php purgeList.php
```

Browser:

```text
Ctrl + Shift + R
```

---

## MediaWiki Update

```bash
composer update
php maintenance/run.php update.php
```
```

---

# .gitignore

```gitignore
# MediaWiki cache
cache/
images/thumb/
images/temp/

# Logs
*.log

# Environment
.env

# Vendor
vendor/
node_modules/

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/

# LocalSettings
LocalSettings.php
```

---

# LICENSE

```text
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files.
```

---

# Recommended Git Commands

```bash
# Initialize repository
git init

# Add remote
git remote add origin https://github.com/your-username/mediawiki-project.git

# Add files
git add .

# Commit
git commit -m "Initial MediaWiki infrastructure setup"

# Push
git push -u origin main
```

---

# Recommended Repository Description

```text
Production-ready MediaWiki infrastructure with extensions, automation, backup scripts, and deployment configuration.
```

---

# Recommended GitHub Topics

```text
mediawiki
php
wiki
devops
nginx
mariadb
ubuntu
mediawiki-extension
wikimedia
docker
```

