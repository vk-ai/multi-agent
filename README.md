# Multi-Agent Sunglasses Campaign System

A sophisticated multi-agent system that automates the creation of marketing campaigns for sunglasses products. The system leverages AI agents to perform market research, generate visual content, create marketing copy, and package comprehensive campaign reports.

## 🏗️ System Architecture

The system consists of four specialized AI agents that work in sequence:

1. **🕵️‍♂️ Market Research Agent** - Analyzes current fashion trends and matches them with product inventory
2. **🎨 Graphic Designer Agent** - Generates campaign visuals and captions using AI image generation
3. **✍️ Copywriter Agent** - Creates compelling marketing quotes based on trends and visuals
4. **📦 Packaging Agent** - Compiles all assets into executive-ready markdown reports

## 🚀 Features

- **Automated Trend Analysis**: Uses web search to identify current sunglasses fashion trends
- **Product Matching**: Intelligently matches trends with available inventory
- **AI-Powered Visual Generation**: Creates custom campaign images using DALL-E 3
- **Dynamic Copywriting**: Generates context-aware marketing quotes
- **Professional Reporting**: Produces formatted executive summaries with all campaign assets

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key (for image generation and language models)
- Tavily API key (for web search functionality)

## 🛠️ Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd multi-agent
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables:
Create a `.env` file in the project root with:
```
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
DLAI_TAVILY_BASE_URL=your_tavily_base_url_if_applicable
```

## 🏃‍♂️ Running the System

### Option 1: Run Individual Agents

You can run each agent separately in the Jupyter notebook:

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `main_agent.ipynb` and run cells sequentially:
   - Run the import cell to initialize all dependencies
   - Run individual agent cells to test specific functionality
   - Each agent includes detailed logging and output visualization

### Option 2: Run Full Pipeline

Execute the complete campaign pipeline with a single command:

```python
# In the notebook, run:
results = run_sunglasses_campaign_pipeline()
```

This will:
1. Perform market research and trend analysis
2. Generate campaign visuals and captions
3. Create marketing quotes
4. Produce a timestamped markdown report

## 📁 Project Structure

```
multi-agent/
├── main_agent.ipynb          # Main notebook with all agent implementations
├── requirements.txt          # Python dependencies
├── .env                     # Environment variables (API keys)
├── tools/
│   └── tools.py            # Tool implementations (search, catalog)
├── utils/
│   ├── utils.py            # Utility functions and logging
│   └── inventory_utils.py  # Product inventory management
└── README.md               # This file
```

## 🎯 Example Output

The system generates:
- **Trend Analysis**: Detailed insights on current sunglasses fashion trends
- **Product Recommendations**: Inventory items that align with identified trends
- **Campaign Visuals**: Custom-generated images with marketing prompts
- **Marketing Copy**: Context-aware quotes and justifications
- **Executive Reports**: Formatted markdown summaries with all assets

## 🔧 Configuration

- **Image Generation**: Uses DALL-E 3 with configurable resolution (default: 1024x1024)
- **Search Results**: Configurable number of search results (default: 5)
- **Catalog Items**: Adjustable product catalog size (default: 10 items)
- **Model Selection**: Supports multiple OpenAI models (default: o4-mini)

## 📊 Dependencies

Key dependencies include:
- `aisuite` - AI model orchestration
- `openai` - GPT and DALL-E API access
- `tavily-python` - Web search functionality
- `pandas` - Data manipulation
- `requests` - HTTP client for API calls
- `jupyter` - Notebook environment

## 🤖 How It Works

1. **Market Research**: The agent searches for current sunglasses trends and analyzes the product catalog to find matching items
2. **Visual Creation**: Based on trend insights, generates custom campaign imagery with appropriate styling
3. **Copy Generation**: Analyzes the generated image and trends to create compelling marketing quotes
4. **Report Packaging**: Combines all assets into a professional markdown report for stakeholders

## 📝 Usage Tips

- Ensure all API keys are properly configured in the `.env` file
- Run cells sequentially in the notebook to maintain state
- Generated images are saved locally and referenced in reports
- Reports are timestamped to prevent overwriting previous campaigns

## 🎨 Customization

- Modify agent prompts in the notebook to adjust tone and style
- Update product catalog in `utils/inventory_utils.py` to reflect current inventory
- Adjust image generation parameters for different visual styles
- Extend with additional agents for more complex workflows
