# 🌱 Crop & Market Advisor for Farmers

**An AI-powered farming assistant on Telegram for crop-health guidance, weather updates, mandi prices, and general crop-care support.**

Built with **n8n, Telegram Bot API, Google Gemini, Supabase, Open-Meteo, and Government of India Agmarknet data**.

> This repository documents the project and includes workflow screenshots and the project presentation. Exported n8n workflow JSON files and deployment credentials are not included yet.

## ✨ Project Overview

Farmers often need to check crop problems, weather conditions, and market prices across different apps and information sources. This project brings these services together in one Telegram chat.

A farmer can send a text message, plant photo, voice note, or location. An n8n-powered AI Agent identifies the request and routes it to the relevant specialist workflow. The bot then returns a concise, practical response.

## 🚜 Key Features

- **Crop-health assistance:** Analyses submitted plant images, checks whether an image is plant-related, and provides cautious guidance about visible symptoms.
- **Weather-based farming advice:** Uses Open-Meteo forecasts to support decisions about spraying, irrigation, and harvesting.
- **Mandi price information:** Retrieves available Agmarknet market records and compares prices by crop and market, including source dates when available.
- **Crop-care recommendations:** Uses a crop knowledge base to provide general farming guidance.
- **Farmer context:** Stores farmer profile information and recent conversation history to support relevant follow-up questions.
- **Telegram interface:** Supports farmer interactions through a familiar chat interface.
- **Alerts:** Includes a scheduled alert workflow for opted-in weather or market notifications.

## 🧰 Technology Stack

| Component | Technology / Service | Purpose |
|---|---|---|
| Workflow automation | n8n | Connects the main workflow and specialist workflows |
| Chat interface | Telegram Bot API | Receives farmer messages and sends responses |
| AI and image analysis | Google Gemini | Understands requests and analyses plant images |
| Database and memory | Supabase / PostgreSQL | Stores farmer profiles, conversation history, and embeddings |
| Weather | Open-Meteo | Supplies weather forecast data |
| Market prices | data.gov.in / Agmarknet | Supplies mandi price records |
| Knowledge base | Google Sheets / Drive | Maintains crop-care source records and knowledge content |

## 🏗️ System Architecture

1. **Input:** The farmer sends a text message, plant photo, voice note, or location through Telegram.
2. **Prepare:** The workflow loads the farmer profile and recent chat context, then identifies the input type, language, topic, crop, and place.
3. **Process:** The AI Agent calls the relevant crop-health, weather, market-price, or crop-care workflow.
4. **Validate:** The system checks image validity, source dates, confidence, missing data, and service errors.
5. **Output:** The bot prepares a concise response and sends it through Telegram. Relevant interactions can be logged, and opted-in alerts can run on schedule.

### Main workflow

![Main n8n workflow](screenshots/main-workflow.webp)

## 🧭 Architecture Diagram

The diagram below shows the end-to-end Telegram interaction flow, specialist services, shared data store, and scheduled alerts.

![Crop & Market Advisor architecture diagram](screenshots/architecture-diagram.webp)

## 🔄 Specialist Workflows

### Weather workflow

Uses location information and the Open-Meteo API to obtain forecast data, then formats it into practical farming guidance.

![Weather workflow](screenshots/weather-workflow.webp)

### Market price workflow

Retrieves available market-price records, splits and processes the results, and prepares crop-price information for the main workflow.

![Market price workflow](screenshots/market-price-workflow.webp)

### Crop recommendation workflow

Reads crop knowledge records and matches them with the farmer's crop-related question to prepare a recommendation.

![Recommendation workflow](screenshots/recommendation-workflow.webp)

### Farmer location workflow

Uses the farmer's location details and a geocoding service to support location-based weather and farming requests.

![Farmer location workflow](screenshots/farmer-location-workflow.webp)

### Alert workflow

Checks weather-related conditions and uses a database query and Telegram messaging to send an alert when the configured condition is met.

![Alert workflow](screenshots/alert-workflow.webp)

## 💬 Telegram Bot Demonstration

The bot is designed to answer crop-health, weather, and mandi-price questions in one Telegram conversation.

### Crop-health example

A farmer can upload a plant photo and receive a possible disease explanation with practical next steps. The response should be treated as guidance, not a substitute for confirmation by an agricultural expert.

![Crop health bot demonstration](screenshots/bot-demo-crop-disease.webp)

### Invalid image handling

If a non-plant image is submitted, the bot asks the user to upload a clear plant image instead of attempting crop diagnosis.

![Invalid image handling](screenshots/bot-demo-invalid-image.webp)

### Weather and market questions

Farmers can ask for local weather information or available mandi prices in natural language.

![Weather and market bot demonstration](screenshots/bot-demo-weather-and-market.webp)

## 🧪 Testing and Validation

The project presentation identifies test areas including:

- Plant photos and unclear or invalid images
- Weather questions and location handling
- Crop and mandi-price queries
- General crop-care questions
- Missing crop or location details
- Mixed-language messages
- API failures and unavailable market records
- Follow-up questions using conversation context

Evaluate the workflow using actual execution results. Record the input, bot response, expected behaviour, and pass/fail outcome. Do not claim a measured accuracy rate unless it has been calculated from completed tests.

## 🚀 Setup

This repository currently contains documentation and screenshots. To run the project, the n8n workflow exports and service configuration must also be added.

1. Install or access an n8n instance.
2. Create a Telegram bot using BotFather and configure its credentials in n8n.
3. Configure Google Gemini credentials.
4. Configure Supabase / PostgreSQL and the required tables.
5. Configure the Open-Meteo and Agmarknet / data.gov.in requests.
6. Import the exported n8n workflow JSON files when they are available.
7. Set the required environment variables and credentials in n8n.
8. Test each specialist workflow independently, then test the complete Telegram flow.

**Important:** Never commit Telegram bot tokens, API keys, database passwords, private farmer records, or other secrets. Store credentials using n8n's credential manager or environment variables.

## ⚠️ Safety and Limitations

- Crop-health outputs are AI-assisted suggestions and may be uncertain. Serious or unclear cases should be referred to a local agriculture officer or Krishi Vigyan Kendra (KVK).
- Follow official crop-protection guidance and product labels. Do not apply pesticides solely on the basis of an uncertain image diagnosis.
- Weather forecasts and mandi records depend on external services and data availability.
- Show the source date for market prices where available. If records are missing, report that they are unavailable rather than inventing prices.
- Ask for missing crop or location details instead of guessing.
- Protect farmer profile information and keep each farmer's conversation context separate.

## 🔮 Future Enhancements

- Voice replies for farmers who prefer audio.
- Expanded Telugu, Hindi, and other regional-language support.
- Location-based nearby mandi discovery.
- A best-market finder using price and travel distance.
- Crop-calendar reminders and follow-up photo comparison.
- Expert hand-off and farmer feedback collection.

## 📁 Repository Contents

```text
.
├── README.md
├── screenshots/
│   ├── main-workflow.webp
│   ├── weather-workflow.webp
│   ├── market-price-workflow.webp
│   ├── recommendation-workflow.webp
│   ├── farmer-location-workflow.webp
│   ├── alert-workflow.webp
│   └── bot-demo-*.webp
├── documentation/
│   └── project-presentation.pptx
└── workflows/
    └── README.md
```

## 👩‍💻 Project Team

- S. Anusha
- P. Saranya
- V. Devi Anusha
- B. Nishitha

**Department:** Data Science  
**Institution:** MRU

### Team profiles

- [S. Anusha](https://www.linkedin.com/in/anusha-seelam-88920b34a/)
- [P. Saranya](https://www.linkedin.com/in/saranya-saroja-potti-69)
- [V. Devi Anusha](https://www.linkedin.com/in/devi-anusha-valluri-976a34357/)
- [B. Nishitha](https://www.linkedin.com/in/baswaraj-nishitha/)

## 🙏 Acknowledgements and References

- [ICAR](https://icar.org.in/) and relevant state agriculture department guidance
- [data.gov.in](https://www.data.gov.in/) / Agmarknet market data
- [Open-Meteo](https://open-meteo.com/)
- [n8n documentation](https://docs.n8n.io/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Gemini documentation](https://ai.google.dev/gemini-api/docs)
- [Supabase documentation](https://supabase.com/docs)

---

**Note:** This project is intended as a farming information assistant. Farmers should verify important crop-protection and selling decisions with reliable local sources and qualified experts.
