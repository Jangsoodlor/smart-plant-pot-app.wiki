In case the API specifications changed, you must do the following:
1. Copy the contents of `api/openapi/moisture.yaml` (or whatever the new API file is) and paste it in [Swagger Editor](https://editor.swagger.io/).
1. Click Generate Server -> Python Flask (This method still works if ublock origins is installed on your browser).
1. Download and extracts it to `/api/`.
1. Rename the newly-extracted folder to match `OPENAPI_STUB_DIR` variable in `api/config.py` file (the default is "stub"). 

In the end, your project structure should look something like this (assuming "stub" is not renamed):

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