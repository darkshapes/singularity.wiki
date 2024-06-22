Welcome to the SabreUI wiki!

quick start guide (single page)
 - windows
 - linux
 - macos???


manual install method (written at length)
```
-> https://www.python.org/ftp/python/3.1.4/python-3.1.4.amd64.msi
cuda toolkit 12.4 link here
c:\Users\Public\Python\python -m venv c:\Users\Public\.sabre
c:\Users\Public\.sabre\Scripts\activate.bat
pip3 install torch==2.3.1+cu121 torchvision --index-url=https://download.pytorch.org/whl/
pip install xformers==0.0.26.post1
pip install packaging
pip install wheel
git clone https://github.com/MaxTretikov/ComfyUI.git
pip install -e
pip install -r requirements.txt
python ComfyUI\main.py --output-directory c:\dfjdkfdkfkd
```

basic usage instructions (this should be part of all included workflows by default)