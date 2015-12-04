## Encompass Python Modules

# Required modules
slowaes
ecdsa
tlslite
qrcode
pyasn1
pyasn1_modules
SocksiPy-branch
ltc_scrypt
darkcoin_hash

* ltc_scrypt & darkcoin_hash are C extension modules, and require a working C compiler

# Installation
  * Simple install is to run encompass' setup.py

          git clone https://github.com/mazaclub/encompass
          cd encompass
          git checkout v0.4.4
          python setup.py install


  * pip 
    - all modules except darkcoin_hash are available via pip
 
          apt-get update && apt-get install -y python-pip git
          pip install ltc_scrypt slowaes ecdsa tlslite qrcode SocksiPy-branch pyasn1 pyasn1_modules 
          git clone https://github.com/vertoe/darkcoin_hash
          cd darkcoin_hash
          python setup.py install
