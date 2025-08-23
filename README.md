# Coverage and Performance Analysis of a Private LoRaWAN Network Deployed in Urban Areas

**Manuscript ID:** IEEE LATAM Submission ID: 9788 

**Authors:**  
- Luís Pereira  
- Lahis Almeida  
- Luca Quiriconi  
- Sérgio Abreu 
- André Printes
- Israel Torné  

**Affiliations:**

 - Institute of Technological Development  - INDT
 - Brazil
---


This repository is responsable for request and analyse data collected through outdoor testbeds of Onkitá project.

<table align="center"><tr><td align="center" width="9999">
<img src="utils/lorawan_route_map_example.png" alt="LoRaWAN route map." align="center" width=400 />
<img src="utils/lorawan_route_heatmap_example.png" alt="LoRaWAN route HEAT map."  align="center" width=400 /> 
</td></tr></table>


## Repository setup

Follow the steps below to setup your python environemnt.

### Clone the repository (HTTP)

```bash
https://github.com/luismenab/onkita-data-analyse.git
```

### Python Environment Setup

1. First, install Python 3.10.3;

2. Install ´pip´ and ´virtualenv´:
```bash
sudo apt-get install python3-pip -y
pip3 install virtualenv 
```

3. Create and activate virtualenv (`.onkita`):
```bash
python3 -m virtualenv .onkita
source .onkita/bin/activate
```

4. Install remain python dependecies:
```bash
pip install -r requirements.txt
```

## Repository usage

Follow the steps below to run the jupyter notebooks.

### Run Jupyter Notebooks
```
jupyter-notebook
```
Copy the url generated in terminal in your webbrowser and choose the desired notebook to be opened. Url example:
```
http://localhost:8888/tree?token=2d030763d87d96bdc75b9dda00b72a2dbb5b6792522e6591
```
