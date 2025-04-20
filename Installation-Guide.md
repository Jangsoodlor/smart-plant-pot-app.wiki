Due to the sudden change of Swagger's business model that made "Generate Server" a paid functionality (with limited 14 days trial), we've decided to include the entire Flask server within our repository. This made the installation process considerably less complicated.
# Prerequisites
- Python 3 is installed on your machine.
- [Set up your ESP32 Data Acquisition Device](https://github.com/knilios/SmartPlantPot) to collect the plant's data.
- Set up your Node-RED workflow.
- [Set up your database](https://github.com/Jangsoodlor/smart-plant-pot-app/wiki/Database-Schema-&-Setup).
# Installation Steps
1. Clone this repository, or download it as a zip file and extract it.
1. Go to `api` directory and copy `config.py.example` to `config.py`.
    ```bash
    cd api
    cp config.py.example config.py
    ```
1. Edit `config.py` and fill in your credentials.
    - <u>**DO NOT**</u> change `OPENAPI_STUB_DIR` unless you changed the API specifications. More details [here](https://github.com/Jangsoodlor/smart-plant-pot-app/wiki/Updating-API-Specifications).
    - PLANT_SENSOR_TABLE and WEATHER_TABLE must be the name of sensor and weather tables in your database respectively.
1. (Optional, but recommended.) [Create python virtual environment](https://docs.python.org/3/library/venv.html#creating-virtual-environments) and [activate it](https://docs.python.org/3/library/venv.html#how-venvs-work).
1. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
# Common Issues
## Pandas cannot be installed.
This is due to `python_dateutil` dependency. Which swagger server requires to be at exactly version 2.6.0. But `python_dateutil` is also a dependency of `pandas`, which is also a dependency of `streamlit`. This led pip to find the suitable version of pandas, which is 2.1.0. But for some reason, it won't install on both of our team members' PC, one is running Linux and the other one is running Windows, both are on python 3.12.
1. Remove `streamlit` from `requirements.txt`.
1. Install streamlit manually.
    ```bash
    pip install streamlit
    ```
1. Install other dependencies.
    ```bash
    pip install -r requirements.txt
    ```
1. Ignore the warnings (trust me, it works).