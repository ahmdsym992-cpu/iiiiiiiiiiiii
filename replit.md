# Overview

This is a Telegram bot that provides temporary email services using the 1secmail API. The bot allows users to generate disposable email addresses, receive messages, and manage their temporary inboxes through Telegram's interface. The bot is now fully operational and running.

# Recent Changes (November 21, 2025)

## Initial Setup
- Installed Python 3.11 and required dependencies (python-telegram-bot, requests)
- Moved TELEGRAM_BOT_TOKEN from hardcoded value to secure environment variables (Replit Secrets)
- Added startup validation check for TELEGRAM_BOT_TOKEN with clear error messages

## Bug Fixes
- Fixed critical bug in `gen_email()` function that was ignoring API-provided domain, causing inbox polling failures
- Fixed URL encoding issue in API calls (changed `&amp;` to `&`)
- Removed Markdown parsing from dynamic email content to prevent BadRequest errors from special characters
- Added URL encoding (urllib.parse.quote) for attachment filenames to support spaces and special characters

## Feature Completions
- Completed all missing commands: myemails, stats, help, delete, read_message
- Added full attachment support with direct download links
- Added error handling with custom error_handler
- Improved UI with emoji icons and better organization
- Added message persistence to database

## Current Status
- Bot is fully functional and running without errors
- All features are working correctly
- Ready for production use

# User Preferences

Preferred communication style: Simple, everyday language in Arabic.

# System Architecture

## Application Structure
The project follows a simple Python-based architecture with two main files:
- `main.py` - A basic entry point with minimal functionality (appears to be a placeholder)
- `Temp/main.py` - The actual Telegram bot implementation using the python-telegram-bot library

## Bot Framework
- **Framework**: python-telegram-bot library
- **Rationale**: Provides a robust, async-friendly interface for Telegram Bot API
- **Key Components**:
  - Command handlers for user interactions
  - Callback query handlers for inline button responses
  - Job queue for periodic tasks (likely for checking new emails)

## Data Storage
- **Database**: SQLite3
- **Schema**:
  - `emails` table: Stores generated email addresses (user_id, email, login, domain, created_at)
  - `messages` table: Stores received messages (email, sender, subject, body, attachments, date)
- **Rationale**: Lightweight, serverless database suitable for single-instance bots with moderate traffic
- **Thread Safety**: Uses `check_same_thread=False` for concurrent access

## Email Service Integration
- **Provider**: 1secmail.com API
- **Supported Domains**: Multiple domains including 1secmail.com, 1secmail.org, wwjmp.com, and others
- **API Operations**:
  - Generate random mailboxes
  - Retrieve message lists
  - Read individual messages
  - Download attachments
- **Rationale**: Free, no-authentication-required temporary email service with simple REST API

## Configuration Management
- **Environment Variables**: Uses `TELEGRAM_BOT_TOKEN` for secure credential storage
- **Error Handling**: Exits gracefully if required environment variables are missing

## User Interface
- **Inline Keyboards**: Uses Telegram's InlineKeyboardMarkup for interactive buttons
- **Async Design**: Leverages asyncio for non-blocking operations
- **Update Handlers**: Processes user commands and callback queries

# External Dependencies

## APIs and Services
- **1secmail API** (https://www.1secmail.com/api/v1/)
  - Purpose: Generate temporary emails and retrieve messages
  - Authentication: None required
  - Endpoints used: genRandomMailbox, getMessages, readMessage

## Python Libraries
- **python-telegram-bot**: Telegram Bot API wrapper
- **requests**: HTTP client for API calls
- **sqlite3**: Database operations (standard library)
- **asyncio**: Asynchronous programming support (standard library)

## Platform Services
- **Telegram Bot API**: Core messaging platform
- **Environment Variables**: Secure storage for bot token (TELEGRAM_BOT_TOKEN)

## Database
- **SQLite3**: Local file-based relational database
  - No external server required
  - Suitable for small to medium-scale deployments
  - May need migration to PostgreSQL or MySQL for production scaling