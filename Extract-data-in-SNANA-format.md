To extract the bulla models in the SNANA 3 column format

- ensure that you have pulled submodules. This will get the files from the [kilonova_models](https://github.com/mbulla/kilonova_models)
```
git submodule update --init --recursive
```

- run the extract script giving a suitable output directory
```
$ for ii in kilonova_models/bns_m1_2comp/nph1.0e+06_mej0.*; do
> kncosmo_extract_data -d $ii -o data_bns_m1_2_comp/ --snana-sed-format
> done
```