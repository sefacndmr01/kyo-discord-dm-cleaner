# Privacy Policy for Kyo Discord DM Cleaner

**Last Updated:** January 2025

## Overview

Kyo Discord DM Cleaner ("the Extension") is a Chrome extension that helps users delete their own Discord direct messages in bulk. This privacy policy explains how we handle user data.

## Data Collection

**We do NOT collect, store, or transmit any user data.**

The Extension operates entirely locally on your device:

- **No Data Collection**: We do not collect, store, or transmit any personal information, messages, or user data.
- **No External Servers**: The Extension does not communicate with any external servers except Discord's official API.
- **No Analytics**: We do not use analytics, tracking, or monitoring services.
- **No Cookies**: We do not set or read cookies.

## How the Extension Works

1. **Token Extraction**: The Extension extracts your Discord authentication token locally from your browser session. This token is never transmitted outside your device.

2. **Discord API Communication**: The Extension uses your token to communicate directly with Discord's official API (`discord.com`) to:
   - Fetch your messages
   - Delete your messages

3. **Local Processing**: All operations (message filtering, deletion logic) happen entirely on your device.

## Permissions Explained

The Extension requests the following permissions:

- **Host Permissions** (`https://discord.com/*`, `https://*.discord.com/*`): Required to communicate with Discord's API for fetching and deleting messages.

These permissions are necessary for the Extension's core functionality and are used exclusively for Discord API communication.

## Data Storage

- **No Local Storage**: The Extension does not use Chrome's storage API to save any data.
- **No Persistent Data**: All data (including tokens) exists only in memory during active use.
- **No Logging**: We do not log or record any user activity.

## Third-Party Services

The Extension only communicates with:
- **Discord API** (`discord.com`): Official Discord API endpoints for message management.

We do not use any third-party analytics, advertising, or tracking services.

## User Control

- You can disable or uninstall the Extension at any time through Chrome's extension management.
- Uninstalling the Extension removes all associated code from your browser.
- The Extension does not create any persistent files or data on your device.

## Security

- **Token Security**: Your Discord token is handled locally and never transmitted to external servers.
- **No Data Transmission**: All operations occur locally on your device.
- **Open Source**: The Extension's code can be reviewed for transparency.

## Changes to This Policy

We may update this privacy policy from time to time. The "Last Updated" date at the top indicates when changes were made.

## Contact

For questions about this privacy policy, please visit: https://kyo.services

## Disclaimer

This Extension is provided "as is" without warranty. Use of this Extension is at your own risk. The Extension developers are not responsible for any consequences resulting from the use of this Extension, including but not limited to account suspension or data loss.

**Important**: This Extension interacts with Discord's API. Use responsibly and in accordance with Discord's Terms of Service. Excessive use may result in account restrictions.

---

**Note**: This Extension is not affiliated with, endorsed by, or associated with Discord Inc.

