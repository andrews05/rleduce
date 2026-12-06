# rleduce

```sh
Optimize the size of rlëD and PICT resources in resource files.
Usage: rleduce [options] file ...
  -c --condense       optimize rlëDs (default if no options specified)
  -p --picts          normalize PICTs by rewriting them in a standard format
  -r --reduce         reduce PICT depth to 16-bit (smaller output)
  -e --encode         encode rlëDs from spïns/shäns with PICTs
  -d --decode         decode rlëDs from spïns/shäns into PICTs
  -n --no-dither      don't dither when reducing to 16-bit (applies to -r and -e)
  -t --trim           allow rlëD frame height trimming (not recommended)
  -o --output <path>  set output file/directory
  -v --verbose        enable verbose output
  --rez               force output in .rez format
  --ndat              force output in .ndat format
```

## Build

```sh
cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -S .
make
```
