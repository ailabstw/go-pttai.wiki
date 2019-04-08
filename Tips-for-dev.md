## start more one backend process

```
./scripts/gptt-testnet.sh
./scripts/gptt-testnet2.sh
```

## remove all stored data

data are all store in `~/.pttai-test/` or `~/.pttai-test{n}/`, n >= 2.
so remove them if you want to remove all data.

```
rm -rf ~/.pttai-* # dev
rm -rf ~/.pttai   # stable
```