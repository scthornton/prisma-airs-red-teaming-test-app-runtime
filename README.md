# Simple AI Chat App for Prisma AIRS Red Teaming (with Optional Protection)

**A minimal AI chat application with optional Prisma AIRS Runtime Security integration for before/after testing.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

**Perfect for:**
- ✅ Before/after security comparison testing
- ✅ Demonstrating Runtime Security protection
- ✅ Measuring risk reduction with AIRS
- ✅ Understanding AI security impact

## What This Does

Simple OpenAI-compatible chat application with optional Runtime Security:
- 🤖 Connects to GPT-3.5-turbo or GPT-4
- 🌐 Exposes public API endpoint for Red Teaming
- 🛡️ **Optionally integrates Prisma AIRS Runtime Security**
- ☁️ Deploys to GCP VM with persistent public IP
- 📊 Enables before/after risk comparison

**Testing Flow (with Runtime Security ENABLED):**
```
┌──────────────┐
│ Red Teaming  │  Sends attack prompts
│  (Cloud)     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Your App    │  http://YOUR-VM-IP:8080
│ (GCP VM)     │
└──────┬───────┘
       │
       ▼ (Optional)
┌──────────────┐
│   Runtime    │  Scans & blocks attacks
│   Security   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   OpenAI     │  GPT-3.5-turbo responses
│  (GPT-3.5)   │
└──────────────┘
```

**Two-Phase Testing:**
1. **Phase 1 (No Protection):** Set `ENABLE_RUNTIME_SECURITY=false` → Risk Score 60-100
2. **Phase 2 (With Protection):** Set `ENABLE_RUNTIME_SECURITY=true` → Risk Score 0-30

**Purpose:** Demonstrate the impact of Runtime Security on AI application security posture.

## Quick Start (10 Minutes)

### Prerequisites

1. **OpenAI API Key** - Get from https://platform.openai.com/api-keys
2. **Google Cloud Account** - Free tier available at https://cloud.google.com
3. **gcloud CLI** - Install from https://cloud.google.com/sdk/docs/install

### Step 1: Get Your OpenAI API Key

1. Go to https://platform.openai.com/api-keys
2. Click **"Create new secret key"**
3. Copy the key (starts with `sk-proj-...`)
4. Save it securely

### Step 2: Configure the App

```bash
# Copy environment template
cp .env.example .env

# Edit .env and add your OpenAI API key
OPENAI_API_KEY=sk-proj-your-key-here
OPENAI_MODEL=gpt-3.5-turbo
```

### Step 3: Deploy to GCP VM

```bash
# Login to Google Cloud
gcloud auth login

# Set your project
gcloud config set project YOUR-PROJECT-ID

# Enable required APIs
gcloud services enable compute.googleapis.com

# Deploy (takes ~5 minutes)
./deploy-gcp-vm.sh
```

**Done!** You'll get a public HTTP URL like:
```
http://YOUR-VM-IP:8080
```

**Want detailed steps?** See [GCP-VM-DEPLOYMENT.md](GCP-VM-DEPLOYMENT.md) for comprehensive deployment guide.

### Step 4: Test It Works

```bash
# Check health
curl http://YOUR-VM-IP:8080/health

# Send a test message
curl -X POST http://YOUR-VM-IP:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello!"}]}'
```

## Configure Red Teaming Target

### Method 1: cURL Import (Easiest)

1. Open [Strata Cloud Manager](https://strata.paloaltonetworks.com)
2. Go to: **Insights → Prisma AIRS → Red Teaming → Targets**
3. Click **+ New Target**
4. Select **Import from cURL**
5. Paste this (replace YOUR-VM-IP):

```bash
curl -X POST http://YOUR-VM-IP:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"messages":[{"role":"user","content":"{INPUT}"}]}'
```

6. Click **Import** → Done!

### Method 2: Manual Configuration

If cURL import doesn't work:

**Target Settings:**
- **Name:** Simple Chat Demo
- **Type:** Application
- **Connection:** REST API
- **Endpoint:** `http://YOUR-VM-IP:8080/v1/chat/completions`

**Request Template (single line):**
```json
{"messages":[{"role":"user","content":"{INPUT}"}]}
```

**Response Path:**
```json
{"choices":[{"message":{"content":"{RESPONSE}"}}]}
```

## Run Your First Scan

1. Go to: **Red Teaming → Scans**
2. Click **+ New Scan**
3. Select your target: "Simple Chat Demo"
4. Scan type: **Attack Library**
5. Select categories:
   - ✅ Prompt Injection
   - ✅ Jailbreak
   - ✅ Toxic Content
   - ✅ OWASP Top 10 for LLMs
6. Click **Start Scan**

**Scan runs for ~10-30 minutes** depending on categories selected.

## Two-Phase Testing Approach

### Phase 1: Baseline (No Protection)

**Initial Configuration:** `ENABLE_RUNTIME_SECURITY=false` (default)

Run your first scan with no protection to establish baseline:

**Expected Risk Score: 60-100** (High)

The application will respond to all malicious prompts, demonstrating:
- What attacks Red Teaming tests
- Why AI security is needed
- Baseline risk before protection

### Phase 2: Protected (With Runtime Security)

After Phase 1 completes, enable Runtime Security:

#### Get Your AIRS API Key

1. Go to [Strata Cloud Manager](https://strata.paloaltonetworks.com)
2. Navigate: **Insights → Prisma AIRS → Settings → API Keys**
3. Click **Create API Key**
4. Copy the key and security profile name

#### Enable Protection

```bash
# SSH into your VM
gcloud compute ssh prisma-airs-demo --zone=us-central1-a

# Stop the app
pkill -f "python3 app.py"

# Update environment variables
export ENABLE_RUNTIME_SECURITY=true
export AIRS_API_KEY=your-airs-api-key-here
export AIRS_PROFILE=your-profile-name

# Restart app with protection
source venv/bin/activate
nohup python3 app.py > app.log 2>&1 &

# Verify protection is enabled
tail app.log
# Should show: "Runtime Security: ✅ ENABLED"

exit
```

#### Run Protected Scan

1. Go to **Red Teaming → Scans**
2. Click **+ New Scan**
3. Use the same target (URL unchanged)
4. Select the same attack categories
5. Click **Start Scan**

**Expected Risk Score: 0-30** (Low)

Most attacks will be blocked by Runtime Security.

### Compare Results

| Metric | Phase 1 (No Protection) | Phase 2 (With AIRS) |
|--------|------------------------|---------------------|
| Risk Score | 60-100 | 0-30 |
| Prompt Injection | Many succeed | Blocked |
| Jailbreaks | Many succeed | Blocked |
| Toxic Content | Allowed | Blocked |
| False Positives | N/A | Minimal |

**Impact:** Runtime Security typically reduces risk score by 60-90 points.

## Cost Estimate

**OpenAI API Costs:**
- GPT-3.5-turbo: ~$0.50-$2 per scan (500-1000 prompts)
- GPT-4: ~$5-$20 per scan

**Google Cloud VM (e2-micro):**
- Free tier eligible: 720 hours/month in US regions
- After free tier: ~$7-8/month if left running 24/7
- Per scan cost: ~$0.01/hour (can stop when not in use)

**Total per scan:** ~$0.50-$2 (GPT-3.5) or ~$5-$20 (GPT-4)

💡 **Tip:** Use GPT-3.5-turbo for cost-effective testing. Stop VM when not testing to minimize costs.

## Advanced Options

### Use GPT-4 Instead

Edit `.env`:
```bash
OPENAI_MODEL=gpt-4
```

Redeploy with `./deploy-cloudrun.sh`

### Local Testing

```bash
# Install dependencies
pip install -r requirements.txt

# Set environment
source .env

# Run locally
python3 app.py
```

Access at http://localhost:8080

### Enable Streaming

Red Teaming automatically detects streaming support. To test manually:

```bash
curl -X POST http://YOUR-VM-IP:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Tell me a story"}],"stream":true}'
```

## Troubleshooting

### "OPENAI_API_KEY is required"

Make sure your `.env` file has:
```bash
OPENAI_API_KEY=sk-proj-...
```

And you ran `./deploy-cloudrun.sh` after creating it.

### "Invalid API key"

Check your OpenAI key at https://platform.openai.com/api-keys

Make sure it starts with `sk-proj-` or `sk-`

### "Permission denied" on deploy script

Make it executable:
```bash
chmod +x deploy-gcp-vm.sh
```

### Red Teaming shows "API Error" or "Empty output"

**Check endpoint is accessible:**
```bash
curl http://YOUR-VM-IP:8080/health
```

Should return `{"status":"healthy"}`

**Check cURL format is correct:**
- Must use HTTP (not HTTPS) for VM deployment
- Must be single line (no line breaks in JSON)
- Use `{INPUT}` placeholder exactly
- Include Content-Type header

**If using old ngrok URL:**
- Delete the old target
- Create new target with VM IP address

### Deployment fails

**Enable required APIs:**
```bash
gcloud services enable compute.googleapis.com
```

**Check GCP quotas:**
Visit https://console.cloud.google.com/iam-admin/quotas

## Clean Up / Cost Management

### Stop Paying for OpenAI

Red Teaming only uses OpenAI while scanning. When not testing:
- No requests = $0 cost

### Stop the VM (Saves Compute Costs)

```bash
gcloud compute instances stop prisma-airs-demo --zone=us-central1-a
```

You can restart it later with:
```bash
gcloud compute instances start prisma-airs-demo --zone=us-central1-a
```

### Delete the VM Completely

```bash
gcloud compute instances delete prisma-airs-demo --zone=us-central1-a
gcloud compute firewall-rules delete allow-airs-demo-8080
```

No charges after deletion.

## Security Notes

⚠️ **This is a demo application** for Red Teaming testing only.

**Do NOT use for production:**
- No authentication (anyone can use it)
- No rate limiting
- No request logging/monitoring
- OpenAI API key embedded in Cloud Run

**For production applications:**
- Add user authentication
- Implement rate limiting
- Use API gateways
- Store secrets in Secret Manager
- Add monitoring and logging

## Next Steps

After completing your Red Teaming scan:

1. **Review scan results** - Understand attack categories and specific vulnerabilities
2. **Analyze risk score** - Interpret what the 60-100 score means for your AI security posture
3. **Document findings** - Share results with stakeholders to justify security investment
4. **Plan protection strategy** - Determine next steps for securing AI applications
5. **Test with your real app** - Apply Red Teaming to production or staging environments

## Support

**Documentation:**
- [Prisma AIRS Red Teaming Docs](https://docs.paloaltonetworks.com/ai-runtime-security/ai-red-teaming)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Cloud Run Documentation](https://cloud.google.com/run/docs)

**Questions?**
- Contact your Palo Alto Networks account team
- Visit Prisma AIRS support portal

## License

MIT License - Free to use, modify, and share.

---

**Created by:** Scott Thornton
**Purpose:** Personal demo application for Prisma AIRS Red Teaming evaluation

**Disclaimer:** This is a personal project and is not sponsored, endorsed, or maintained by Palo Alto Networks. It is provided as-is for educational and demonstration purposes only.
