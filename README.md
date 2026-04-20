# RME System Sizing and Pricing Engine

## Overview

A solar/energy system sizing and pricing calculation engine for RME. It receives a sizing request via webhook, retrieves lead data from Airtable, calls the Artemis API for property assessment, runs sizing and pricing calculations (including territory-based pricing and adders), writes the output back to Airtable, and flags leads that need manual review. Results are returned via webhook response.

## How It Works

```
Webhook (sizing request) -> Airtable (get lead data) -> Artemis (property assessment) -> Code (sizing + pricing calculation) -> Airtable (write output) -> If needs manual review: send email alert -> Return sizing response
```

## Integrations

- **Airtable** - Lead data and sizing output storage
- **Artemis** - Property assessment API
- **Email** - Manual review notifications

## Setup

1. Import `RME_System_Sizing_Pricing_Engine.json` into your n8n instance.
2. Configure Airtable credentials and table IDs.
3. Update the Artemis API endpoint.
4. Activate the workflow.
