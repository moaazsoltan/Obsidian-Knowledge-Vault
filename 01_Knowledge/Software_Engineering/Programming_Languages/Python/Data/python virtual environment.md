---
tags:
  - venv
  - python
  - virtual_enviroment
aliases: 03b4a2b8-2660-4958-b9ac-86bc2d94dcd6
modified: 2026-02-17 11:15:26
---
https://gist.github.com/Geoyi/d9fab4f609e9f75941946be45000632b
```bash
py -m venv venv
venv\scripts\activate or source venv/bin/activate
```
[[01_Knowledge/Software_Engineering/Programming_Languages/Python/Virtual Enviroment/Setting up virtual environment]]

#### references
[[01_Knowledge/Software_Engineering/Programming_Languages/Python/Virtual Enviroment/virtual environments]]
# Assigning a specific python version

| Command                      | Python Version in Venv                         | Reliability        |
| ---------------------------- | ---------------------------------------------- | ------------------ |
| `python3.12 -m venv ids-env` | Always 3.12.3                                  | ✅ Safe (explicit)  |
| `venv venv`                  | Depends on system default (`python --version`) | ❌ Risky (implicit) |
```bash
git clone <your-repo>
python3.12 -m venv ids-env
source ids-env/bin/activate
pip install -r requirements.txt
```


```bash
python3.12 -m venv ids-env
source ids-env/bin/activate
  
pip install --upgrade pip pip install pandas scikit-learn shap lime matplotlib jupyter # For deep learning (optional): pip install tensorflow torch



```
