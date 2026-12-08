## Moumita Heena Haque Sunayna

Undergraduate researcher in Computer Science and Engineering at **BRAC University**, Dhaka, working on deep learning for satellite imagery. I care about evaluation as much as accuracy: leakage-free splits, fair comparison between models and uncertainty estimates that can be trusted. I want to extend this work into computer vision, medical image analysis and data analysis, and to develop new methods rather than only apply existing ones.

### Research interests
- Methodological development: new architectures and training strategies
- Reliable deep learning: uncertainty calibration, Bayesian neural networks, ensembles
- Efficient AI: capacity-matched comparison of architectures
- Computer vision and medical image analysis: encoder–decoder segmentation
- Explainable AI: SHAP and ablation studies
- Time-series and predictive modelling under distribution shift
- Data analysis and AI for public health, agriculture, animal welfare and social good

### Research
- **Morphology-Aware Multi-Sensor Fusion for Fine-Scale Urban Land Surface Temperature Downscaling in a High-Density Megacity**: journal manuscript, second author (to be submitted to IEEE JSTARS). Twenty-one convolutional, transformer and classical models compared under a whole-date, leakage-audited protocol at an equal parameter budget; residual U-Net reaches 1.73 K RMSE at 30 m.
- **A Data-Driven Analysis of Urban Heat Islands Using Satellite Imagery and Hybrid Deep Learning Techniques**: undergraduate thesis, BRAC University (2026). Links urban heat island intensity in Dhaka to reported dengue incidence.
- **In progress:** urban waste-heat recovery potential; post-disaster damage triage from before-and-after imagery; detection of unregistered industry from multi-sensor pollution signals.

### Tools
**Machine learning:** PyTorch · TensorFlow/Keras · scikit-learn · XGBoost · LightGBM · SHAP  
**Data and geospatial:** NumPy · pandas · xarray · rasterio · GDAL · Google Earth Engine · QGIS · ArcGIS  
**Programming:** Python · C · C++ · Java · JavaScript · HTML · CSS · SQL (MySQL)  
**Web:** React · Node.js · Express · MongoDB  
**Other:** Git · Jupyter · LaTeX · Netlify

### Projects
- [Polyp Segmentation with Calibrated Uncertainty](https://github.com/sunayna-h/polyp-segmentation-uncertainty): U-Net vs attention U-Net on colonoscopy images (Kvasir-SEG) at an equal parameter budget, with a split that keeps near-duplicate video frames together and Monte Carlo dropout uncertainty. Dice 0.82 on held-out images; pixel uncertainty detects segmentation errors with AUROC 0.90; temperature scaling more than halves calibration error. Attention gates did not help at this budget.
- [FinAssist](https://github.com/sunayna-h/FinAssist2): full-stack personal-finance assistant (React, Node.js, Express, MongoDB)
- [Employee Management System](https://github.com/sunayna-h/employee_management): team MERN project; I built the task and objective management module, where an AI model (Google Gemini) reads an uploaded project document and drafts tasks for a manager to review
- Cycle-tracking web application (PHP, MySQL)

### Contact
Portfolio: [sunayna-portfolio-five.vercel.app](https://sunayna-portfolio-five.vercel.app) · sunaynahaque2002@gmail.com · ORCID [0009-0008-9239-8525](https://orcid.org/0009-0008-9239-8525)
