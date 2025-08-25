# SecDataOps Platform – Production Ready Pipeline

## Features
- **Full MITRE coverage:** 10 TTPs, 1000 events per TTP, 100 benign per TTP
- **Robust modular notebooks:** Data generation, enrichment, detection, explainability, alerting, dashboard
- **Config-driven:** Easily adjust parameters via YAML configs
- **Logging & validation:** Ensures pipeline correctness and auditability
- **False positive control:** No benign events alerted

## How to Run
1. **Install dependencies**  
   `pip install -r requirements.txt`
2. **Run each notebook in order:**  
   1. `01_data_ingestion_production.ipynb`
   2. `02_enrichment_production.ipynb`
   3. `03_detection_production.ipynb`
   4. `04_explainability_production.ipynb`
   5. `05_alerting_production.ipynb`
   6. `streamlit run 06_dashboard_streamlit.ipynb`
3. **Configure via YAML files in `configs/`**  
   Adjust event volume, thresholds, mapping, etc.
4. **Check logs in `logs/`** for validation and audit.

## Customization
- **Add new TTPs:** Update list in `01_data_ingestion_production.ipynb`
- **Change thresholds or fields:** Edit YAML config files
- **Integrate with orchestration:** Wrap scripts in Airflow DAGs, CI/CD

## Security and Governance
- All code supports audit logging, parameterization, and robust error handling for production.

## Support
- For additional orchestration, security integration, or cloud deployment, see the architecture docs or request detailed guides.