# Installation Guide & Common Issues
Due to the sudden change of Swagger's business model that made "Generate Server" a paid functionality (with limited 14 days trial), we've decided to include the entire Flask server within our repository.
## System Requirements
You must have python 3 (or newer) installed on your machine.
## Installation Steps
1. Clone this repository, or download it as a zip file and extract it.
1. Change your current working directory to the project's directory, if you haven't done so already.
    ```bash
    cd smart-plant-pot-app
    ```
1. Go to `api` directory and copy `config.py.example` to `config.py`
1. Edit `config.py` and fill in your credentials (<u>**DO NOT**</u> change `OPENAPI_STUB_DIR`. More details in the next section.).
1. [Create python virtual environment](https://docs.python.org/3/library/venv.html#creating-virtual-environments) and [activate it](https://docs.python.org/3/library/venv.html#how-venvs-work).
1. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## If api/openapi/moisture.yaml is changed
In case the API specifications changed, you must do the following:
1. Go to `api/openapi/moisture.yaml`.
1. Copy the contents of `api/openapi/moisture.yaml` and paste it in [Swagger Editor](https://editor.swagger.io/).
1. Click Generate Server -> Python Flask (This method still works if ublock origins is installed on your browser).
1. Download and extracts it to `/api/`.
1. Rename the newly-extracted folder to match `OPENAPI_STUB_DIR` variable in `api/config.py` file (the default is "stub"). 

At the end of the installation, your project structure should look something like this (assuming "stub" is not renamed):

```
.
├── api/
│   ├── openapi/
│   │   └── moisture.yaml
│   ├── stub/
│   │   └── swagger_server/
│   ├── config.py
│   ├── app.py
│   └── ...
├── frontend/
│   ├── main.py
│   └── ...
├── test/
│   └── ...
├── requirements.txt
├── README.md
└── ...
```
## Common Issues
### Pandas cannot be installed.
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