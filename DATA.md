# Data Access

The raw data files are not included in this repository as they are licensed through the UK Data Service and cannot be redistributed.

Both datasets can be downloaded for free after registering at [ukdataservice.ac.uk](https://ukdataservice.ac.uk):

| Dataset | Study Number | File needed |
|---|---|---|
| Health Survey for England 1999 | 4365 | `HSE_1999.dta` |
| Health Survey for England 2019 | 8860 | `HSE_2019.dta` |

Once downloaded, place the files in the following structure:

```
data/
└── raw/
    └── UKDA-4365-stata/
        ├── HSE_1999.dta
        └── HSE_2019.dta
```

Note: in the original archive the 2019 file was stored inside the UKDA-4365 folder rather than UKDA-8860. The notebooks reflect this.
