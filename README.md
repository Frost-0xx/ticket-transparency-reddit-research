# Ticket Transparency – Reddit Research Module

This repository documents a read-only Reddit monitoring workflow used to better understand public discussions around event ticket pricing, availability, and marketplace transparency.

## Purpose

Many Reddit discussions highlight recurring issues such as:

- Sold-out events
- Dynamic pricing confusion
- High service and processing fees
- Differences between primary and secondary marketplaces
- Promo code usage questions

This module aggregates high-level, anonymous trend signals from publicly available Reddit posts and comments in order to improve pricing transparency logic in a browser-based ticket comparison tool.

## How It Works

- Uses Reddit API in read-only mode
- Monitors selected ticket-related subreddits
- Classifies public posts based on topic categories
- Aggregates non-personal trend data
- Does NOT post automatically
- Does NOT reply automatically
- Does NOT send direct messages
- Does NOT store personal user data
- Does NOT redistribute Reddit content

The system is implemented using server-side workflow automation (n8n).

## Scope of Use

The application:
- Accesses only publicly available Reddit content
- Operates within Reddit API rate limits
- Does not perform engagement automation
- Does not circumvent subreddit rules

All participation on Reddit, if any, remains fully manual and compliant with community guidelines.

## Architecture

- Server-side workflow automation (n8n)
- Read-only Reddit API access
- No client-side Reddit automation
- No scraping outside of official API endpoints

## Status

Active research and product improvement phase.

## Read-Only Data Flow Architecture

Reddit API (read-only)
        ↓
n8n Workflow
        ↓
Trend Classification
        ↓
Product Logic Improvement
