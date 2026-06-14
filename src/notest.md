# Activate Conda Environment

`$ conda activate  /opt/anaconda3/envs/mini-rag-app`

# Launch uvicorn server client

` $ uvicorn main:app`
`$ uvicorn main:app --reload --host 0.0.0.0 --port 5000`

 <!-- el reload bch mta93dsh taborti for each update (only in dev mch fl production)
    host 0.0.0.0 t5alih acceb
    Auto-restarts the server whenever you change/save code.
    Useful during development.  
    --host 0.0.0.0
    Makes the server accessible from outside your computer (same network, Docker, etc.).
    localhost → only your PC
    0.0.0.0 → all devices can access it
    --port 5000
    Runs the app on port 5000.
    Access it via:
    http://localhost:5000
-->


# boiler plate templates 

# MCV :  (Model-View-Controller) is a popular software design pattern that separates application logic into three distinct layers to organize code and improve maintenance.