# Requirements
1. Python 3 is installed on your machine.
1. You have a working ESP32 micro-controller board wiht ZX-SOIL sensor for data collection.
1. You have MySQL database hosted somewhere.

# Prerequisites
## Database Setup
1. [Set up your database](https://github.com/Jangsoodlor/smart-plant-pot-app/wiki/Database-Schema-&-Setup).

## Set Up Data Collection device and Node-RED
1. [Set up your ESP32 device with MicroPython data-collection code](https://github.com/knilios/SmartPlantPot?tab=readme-ov-file#set-up-the-esp32-device) to collect the plant's data.
1. [Set up your Node-RED workflow](https://github.com/knilios/SmartPlantPot?tab=readme-ov-file#set-up-node-red).

If you receive the code via [KU CPE's Term Project Management](https://ecourse.cpe.ku.ac.th/tpm/), the steps, as well as micropython codes and Node-RED workflow is available under `readme.md` file in the "kidbright" folder.

# Set up App & APIs
1. Clone this repository, or download it as a zip file and extract it.
    - If you receive the code via [KU CPE's Term Project Management](https://ecourse.cpe.ku.ac.th/tpm/), the code is already included in the "app" folder.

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