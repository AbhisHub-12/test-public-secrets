# Test Public Secrets

⚠️ **This is a test repository containing FAKE credentials for testing secret scanning workflows**

## Purpose

This repository is used to test:
- TruffleHog secret scanning integration
- GitHub Actions workflow for secret detection
- ClickUp integration for security findings
- Secret detection patterns and verification

## Contents

All credentials in this repository are:
- ✅ **FAKE** and non-functional
- ✅ Match known secret patterns (AWS, GitHub, Stripe, etc.)
- ✅ Used for testing detection pipelines
- ❌ **NOT real credentials** - they will not work

## Testing Coverage

The dummy secrets test detection of:
1. **AWS Credentials** - Access Key ID and Secret Access Key
2. **GitHub Tokens** - Personal Access Tokens (PAT)
3. **Stripe API Keys** - Test mode keys
4. **Slack Webhooks** - Webhook URLs and bot tokens
5. **Database URLs** - PostgreSQL and MongoDB connection strings
6. **Generic API Keys** - Various formats
7. **JWT Tokens** - Bearer tokens

## Expected Behavior

When TruffleHog scans this repository:
- ✅ Secrets are **detected** by pattern matching
- ⚠️ Marked as **unverified** (not active credentials)
- 📊 Appear in scan reports with severity levels
- 🔔 May trigger notifications/issues based on thresholds

## Files

- `.env.example` - Environment variables format
- `config.json` - Configuration file format
- `README.md` - This file

---

**Note**: This repository is intentionally public and contains fake secrets for testing purposes only.
