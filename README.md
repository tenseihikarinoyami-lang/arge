# Bot 3: Unified Advanced Trading Bot

Bot 3 is a hybrid project combining the high-performance core of Bot 1 with the modern, premium web interface of Bot 2.

## 🚀 Key Features

*   **Premium Web Dashboard**: Built with React, TypeScript, and shadcn/ui.
*   **Ensemble ML Model**: Combines Random Forest, XGBoost, and LightGBM with automated class balancing (SMOTE).
*   **Stealth Capture**: Passive network interception and WebSocket monitoring to avoid broker detection.
*   **Human-Like Interactions**: Randomized mouse movements and typing delays.
*   **Risk Firewall**: Automatic kill-switch for drawdown and consecutive loss protection.
*   **Shadow Mode**: Test strategies in real-time without risking real capital.

## 🛠️ Setup & Installation

1.  **Clone / Download** this directory.
2.  **Install Python Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Install Frontend Dependencies**:
    ```bash
    cd app
    npm install
    cd ..
    ```
4.  **Configuration**: Edit `config.json` to set your broker (Quotex/PocketOption), trade amount, and risk limits.

## 🚦 How to Run

Simply execute the unified startup script:
```bash
start_all.bat
```
This will launch:
1.  **FastAPI Backend**: Port 8000
2.  **React Frontend**: Port 5173 (Development mode)
3.  **Core Bot Engine**: Initialized and ready.

## 📊 Monitoring
- **Web Dashboard**: `http://localhost:5173`
- **API Status**: `http://localhost:8000/api/health`
- **Logs**: Detailed logs available in `logs/trading_bot_YYYYMMDD.log`

## ⚖️ Disclaimer
Trading binary options involves high risk. This bot is for educational and research purposes. Use it at your own risk.
"# arge" 
