Smart Edge-Based Packaging Quality Monitoring System for Paint Manufacturing
Overview
This project is a prototype system that integrates IoT-enabled load cell sensors with AI-driven anomaly detection to ensure accurate packaging quality in the paint manufacturing industry.
It captures packaging weight data, processes it on the edge for real-time anomaly detection, and integrates with cloud platforms (Azure, Power Platform, IoT frameworks) for extended analytics. A web-based dashboard provides real-time monitoring, reporting, and batch management for quality assurance teams.

FEATURES
IoT Integration: Simulated load cell sensors for packaging weight monitoring.

AI/ML Anomaly Detection: Detects underfilled or overfilled paint cans in real time.

Edge + Cloud Connectivity: Supports local anomaly detection and cloud synchronization via Azure and Power Platform.

User Dashboard: Web interface for login, reporting, anomaly alerts, and batch configuration.

Simulator Tools: Load Cell Simulator for testing and validation.

PROJECT STRUCTURE 
├── app.py                     # Main application  
├── integration_manager.py      # IoT/Cloud integration handler  
├── load_cell_simulator.py      # Load cell simulator  
├── load_cell_simulator_enhanced.py  
├── azure_integration.py        # Azure connectivity  
├── power_platform_integration.py  
├── templates/                  # HTML templates for dashboard  
│   ├── index.html  
│   ├── ai_dashboard.html  
│   ├── ml_anomaly.html  
│   ├── reports.html  
│   └── set_batch.html  
├── weight_log.csv              # Sample log data  
├── users.db                    # User database (SQLite)  
└── README.md                   # Project documentation  

INSTALLATION
Prerequisites
Python 3.10+
pip (Python package manager)

Steps
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

# Install dependencies
pip install -r requirements_enhanced.txt

# Run the application
python app.py

USAGE
Launch the app → Open browser at http://localhost:5000/.
Login/Register as a user.
Configure packaging batch settings.
View real-time anomaly detection results in the dashboard.
Generate reports and monitor logs.

DASHBOARD
AI Dashboard → Shows anomaly detection results.
Reports Page → Displays historical packaging quality logs.
Batch Settings → Configure expected weight thresholds.

INTEGRATIONS(optional)
Microsoft Azure → Cloud storage and analytics.
Microsoft Power Platform → Data flows and reporting dashboards.
IoT Frameworks → Future extension for real sensor connectivity.

FUTURE ENHANCEMENTS 
Integration with real load cell hardware.
Advanced ML models for predictive quality analytics.

License
This project is licensed under the MIT License – feel free to use and modify.
