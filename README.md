# SwingTracerDemo

SwingTracerDemo analyzes golf swing videos, overlays body movement and joint angles, and lets you compare two swings side by side and save reports.

## Run locally

Use Python 3.12 and install FFmpeg so it is available on your `PATH`.

```bash
git clone https://github.com/ethannakpil-afk/SwingTracerDemo.git
cd SwingTracerDemo
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5031](http://127.0.0.1:5031) in your browser.
