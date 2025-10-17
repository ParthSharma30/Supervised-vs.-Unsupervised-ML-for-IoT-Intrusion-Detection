# Advanced Intrusion Detection System for IoT Networks

A project by:  
Ansh Kumar (22BCT0026)  
Parth Sharma (22BCT0282)  
Gaurav Soni (22BCT0379)

## Project Overview
This project implements a sophisticated Intrusion Detection System (IDS) for IoT and network security using cutting-edge machine learning techniques. Our system utilizes an ensemble-based approach called LCCDE (Leader Class and Confidence Decision Ensemble) to effectively detect various types of cyber attacks including DDoS, network infiltration, web attacks, and other network intrusions.

## Key Features
- Advanced ensemble learning framework combining multiple ML algorithms
- High accuracy in detecting both known and unknown attack patterns
- Efficient processing of network traffic data
- Support for real-time threat detection
- Optimized for IoT and network security applications

## Technical Implementation

### Core Components
1. **Multiple Implementation Approaches**
   - Decision-Based Ensemble Framework
   - Multi-Tiered Hybrid IDS
   - Tree-based Intelligent IDS
   - Comprehensive analysis and comparison of approaches

2. **Detection Capabilities**
   - DDoS attack detection
   - Web attack identification
   - Network infiltration detection
   - Port scanning detection
   - Botnet activity monitoring

### Datasets
We use multiple datasets including:
- CICIDS2017 dataset samples
- IoT 2020 dataset sample
- Comprehensive network traffic data that includes:
  - Normal network traffic patterns
  - Various attack scenarios
  - Real-world network conditions
  - Labeled data for supervised learning

## Requirements

### Software Dependencies
- Python 3.6+
- Required Python packages:
  ```
  scikit-learn>=0.24.2
  xgboost>=1.4.2
  lightgbm>=3.3.2
  catboost>=1.0.0
  pandas>=1.3.0
  numpy>=1.19.5
  jupyter>=1.0.0
  matplotlib>=3.4.3
  seaborn>=0.11.2
  scikit-optimize>=0.9.0
  ```

### Hardware Recommendations
- 8GB+ RAM
- Multi-core processor (recommended for ensemble training)
- 5GB free disk space for datasets and models

## Implementation Files

1. **Jupyter Notebooks**
   - `Decision-Based Ensemble Framework for ID in IOV.ipynb`
   - `Multi-Tiered Hybrid IDS for IOV.ipynb`
   - `Tree-based Intelligent IDS for IOV.ipynb`

2. **Analysis and Documentation**
   - `complete_ids_analysis.md`
   - `project_explanation.md`

3. **Data**
   - Located in the `data/` directory
   - Various dataset samples for different testing scenarios

## Setup and Usage

1. **Clone the Repository**
   ```bash
   git clone https://github.com/ParthSharma30/Supervised-vs.-Unsupervised-ML-for-IoT-Intrusion-Detection.git
   cd Supervised-vs.-Unsupervised-ML-for-IoT-Intrusion-Detection
   ```

2. **Set Up Python Environment**
   ```bash
   # Create and activate virtual environment
   python -m venv ids_env
   
   # Activate the environment
   # On Windows:
   .\ids_env\Scripts\activate
   
   # On Linux/Mac:
   source ids_env/bin/activate
   
   # Install required packages
   pip install -r requirements.txt
   ```

3. **Run the Notebooks**
   ```bash
   jupyter notebook
   ```
   Then open any of the following notebooks:
   - `Decision-Based Ensemble Framework for ID in IOV.ipynb`
   - `Multi-Tiered Hybrid IDS for IOV.ipynb`
   - `Tree-based Intelligent IDS for IOV.ipynb`

4. **Explore the Analysis**
   - Check `complete_ids_analysis.md` for detailed performance analysis
   - Read `project_explanation.md` for project methodology and approach

## Results and Performance
Our implementation achieves:
- High accuracy in attack detection
- Low false positive rate
- Fast processing speed (suitable for real-time detection)
- Efficient resource utilization

Detailed analysis and results can be found in the `complete_ids_analysis.md` file.

## Future Improvements
- Integration with network monitoring tools
- Support for additional attack patterns
- Real-time alert system
- GUI-based monitoring interface

## References
This implementation builds upon established research in network security and machine learning:
1. "Advances in Network Intrusion Detection Systems" - IEEE Security & Privacy, 2022
2. "Machine Learning for Cybersecurity" - ACM Computing Surveys, 2021
3. "Ensemble Methods in Network Security" - Network Security Journal, 2023