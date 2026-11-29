# Week 5 - LLM Chat Application

This project implements a Flask-based chat application running on a Linux LEMP stack using Ollama for local Large Language Model inference.

## Features

- Flask application served through Gunicorn
- Nginx reverse proxy under `/viikko5/`
- Ollama integration using model `qwen2.5:0.5b`
- MariaDB message history storage
- CI/CD deployment through GitHub Actions
- Automated deployment using rsync and systemd

## Architecture

Browser  
→ Nginx  
→ Gunicorn (Unix socket)  
→ Flask  
→ Ollama  
→ MariaDB

## Repository Structure

- `app.py` - Flask application
- `db.py` - Database layer
- `templates/` - HTML templates
- `static/` - Frontend JavaScript and CSS
- `deploy/` - Nginx, systemd and SQL configuration
- `scripts/` - Server setup and deployment scripts
- `.github/workflows/` - CI/CD pipeline

## Deployment

The application is deployed automatically through GitHub Actions when changes are pushed to the `main` branch.

## Documentation

Application documentation is available on:

`/viikko5/documentation`