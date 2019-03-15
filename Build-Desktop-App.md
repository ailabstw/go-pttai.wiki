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
make gptt-windows-amd64
cd build/electron
npm i
npm run dist && npm run dist-win
```
