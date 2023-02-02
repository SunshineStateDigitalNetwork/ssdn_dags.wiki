# mantus configs

[ssdn_manatus_configs](https://github.com/SunshineStateDigitalNetwork/ssdn_manatus_configs) store
the harvesting and transformation data required by manatus. Three files control the program's
behavior.

1. `manatus.cfg` - defines basic settings such as input, output, and log file locations
1. `manatus_harvests.cfg` - partner harvest information 
1. `manatus_scenarios.cfg` - partner data transformation information

## `manatus.cfg`


## `manatus_harvests.cfg`

The harvests config file contains all of the information needed to collect metadata from
the partners. Every partner is entered as a single entry. Additional information required
are the URL for the metadata API, list of sets to harvest, and the metadata prefix.

```Example
[sample_partner_one]
oaiendpoint = https://example.org/partner_one/oai
setlist = oai_set_1, oai_set_2
metadataprefix = oai_dc

[sample_partner_two]
oaiendpoint = https://example.org/partner_two/json_api
setlist = json_set_1, json_set_2
metadataprefix = json
```

## `manatus_scenarios.cfg`

Scenarios define how harvested metadata is mapped into DPLA MAPv3 JSON. Entry names should
match what is recorded in the harvests config. Additional data recorded in the entry is
the manatus scenario, name of the mapping function, dataprovider and an optional 
intermediate provider.

```Example
[sample_partner_one]
scenario = SSDNDC
map = ssdn_dc_map
dataprovider = 

[sample_partner_two]
scenario = SSDN_JSON
map = ssdn_json_map
dataprovider = Partner Two
intermediateprovider = Partner One
```

## Git branch information


