```
ERROR: Failed building wheel for pynacl
Failed to build bcrypt cryptography pynacl
ERROR: Could not build wheels for bcrypt, cryptography, pynacl, which is required to install pyproject.toml-based projects
```
try:
```
pkg install clang python libffi openssl libsodium
SODIUM_INSTALL=system pip install paramiko
```
------------------------------------------------------------
```
ERROR: Failed building wheel for ruamel.yaml.clib     Failed to build ruamel.yaml.clib
ERROR: Could not build wheels for ruamel.yaml.clib, which is required to install pyproject.toml-based projects
```
try:
```
pip install ruamel.yaml==0.17.21
```
