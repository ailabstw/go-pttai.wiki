# Pre-require

1. python2, pip
2. node, npm
3. golang


# Step to build mac app

```bash
git clone https://github.com/ailabstw/go-pttai.git --recursive
cd go-pttai
./scripts/setup.sh
cd ..
./scripts/build_static.sh
make gptt
cd build/electron
npm i
npm run dist
# And the installer will be in the dist/ folder
```
