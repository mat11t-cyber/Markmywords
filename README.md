# 📝 Martin's Mark My Words

A professional WJEC GCSE Biology marking system powered by Grok AI. Automatically marks student scripts, generates color-coded Excel reports, and creates individual Word feedback documents.

## Features

- 🤖 **AI-Powered Marking**: Uses Grok 4 to mark student scripts
- 📊 **Excel Reports**: Color-coded performance analysis
- 📄 **Word Documents**: Individual student feedback reports
- 💰 **Credit-Based System**: Pay only for what you use
- 🎯 **Customizable Targets**: Add improvement targets to student reports

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/mat11t-cyber/Markmywords.git
   cd Markmywords
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Setup

### API Keys
Update the following API keys in `app.py`:
- `STRIPE_API_KEY`: Your Stripe test/live key
- `XAI_API_KEY`: Your XAI (Grok) API key

## Usage

1. **Start the app**
   ```bash
   streamlit run app.py
   ```

2. **Upload student scripts** (PDF format)

3. **Enter marking scheme** from WJEC specification

4. **Review results** with color-coded Excel and Word reports

## How It Works

### Step 1: Upload Scripts
Upload a combined PDF of all student scripts and specify the maximum marks.

### Step 2: Enter Marking Scheme
Paste the full WJEC marking scheme. The system will analyze the cost (50% markup applied to Grok token costs).

### Step 3: Review Results
- View individual student scores and feedback
- Download color-coded Excel spreadsheet
- Generate Word reports with customizable improvement targets

## Pricing

- Base token cost: £0.48 per batch
- Markup on tokens: 50%
- **Effective cost: £0.72 per batch**

## Color Coding (Excel)

- 🟢 **Dark Green**: Score ≥ 110% of question average
- 🟢 **Light Green**: Score ≥ 90% of question average
- 🟡 **Amber**: Score ≥ 75% of question average
- 🔴 **Red**: Score < 75% of question average

## Requirements

- Python 3.8+
- See `requirements.txt` for full dependencies

## Credits System

Start with £0.50 in credits. Top up anytime to continue marking.

## Support

For issues or feature requests, please open a GitHub issue.

---

**Martin's Mark My Words** • Powered by Grok AI
