## AI-Assisted SOC Triage

A lightweight Python tool that ingests Wazuh SIEM JSON alerts and uses the Gemini API (`google-genai` SDK) to generate structured Tier-1/Tier-2 SOC triage reports—mapping events to severity, MITRE ATT&CK tactics/techniques, True Positive likelihood, containment steps, and NIST CSF / ISO 27001 controls.

 ##Tech Stack
- Python 3.12
- Google GenAI SDK (`google-genai`)
- `python-dotenv` (secure API key handling)
- Wazuh SIEM Alert JSON format

## Setup
```powershell
pip install google-genai python-dotenv
# Add your key to .env as: GEMINI_API_KEY=your_key_here
python triage.py
