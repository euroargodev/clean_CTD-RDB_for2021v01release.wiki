Welcome to the CTD-RDB_2020 wiki!

All the scripts used to improve the contents of the CTD-RDB for Argo DMQC (v2019) in preparation for the 2020v1 version are stored in this repository. It does not include the scripts use to add new profiles (see update 2020 repository - pending)

The improvements are:
* Remove bad data: 
> * Remove bad samples (out of range and incomplete pressure-temperature-salinity triplets)
> *  Remove profiles that do not fit the selection criteria (out of box limits, shallower than 900 dbar, non monotonically increasing pressure)
* Remove duplicates
> * Exact metadata duplicates
> * Content duplicates 
> * Near metadata (nearby) duplicates. _This needs to be discussed: Distance in time and space and depth range for comparison of the profiles_

Decisions on which profile to keep/delete follow the criteria described in the [MOCCA report on the update of the CTD-RDB for the Nordic Seas (2019v1) ](https://www.euro-argo.eu/content/download/142333/file/D4.4.5%20Report%20on%20the%20update%20of%20the%20CTD%20reference%20database%20for%20Salinity%20DMQC%20in%20the%20Nordic%20Seas_v1.0.pdf) with small modifications.