The initial purpose of the cleaning procedure was to remove bad samples, bad profiles and duplicated profiles from the CTD-RDB 2019v01, for the boxes in the Atlantic Sector of the global Ocean. 

The results of this initial check revealed that an error in an older update (2012v1) have resulted in some mislabeled profiles in some boxes (as is described for boxes 1700, 7600, and 7701 in the [MOCCA report on the update of the CTD-RDB for the Nordic Seas (2019v1) ](https://www.euro-argo.eu/content/download/142333/file/D4.4.5%20Report%20on%20the%20update%20of%20the%20CTD%20reference%20database%20for%20Salinity%20DMQC%20in%20the%20Nordic%20Seas_v1.0.pdf)). Therefore the scripts were run for all boxes (except Med and Black Seas) to identify all boxes potentially affected by the 2012v1 error. The metrics used to identify them were the number of shallow profiles, number of duplicated profiles with same metadata but different contents and the number of duplicated profiles with same contents but different metadata (see a6_boxes2check.m). The scripts used in this first step are stored in branch **check2019v01**.

This information was shared with Christine Coatanoan (@IFREMER), who created an interim version of CTD-RDB were the errors of the 2012v1 update were corrected (boxes were rebuilt). Another improvement in the interim version (2020v1) is that the Qclevel variable reflects better the origin of the profiles.

The scripts used to clean the CTD-RDB 2020v1 are stored in the **master** branch.

Afterwards, profiles obtained from UDASH and ICES were added in the Nordic Seas (same ones as for the 2019v1 - MOCCA report), as well as new profiles obtained from PIs. Moreover, UDASH profiles were added to the previously empty boxes in the Europe/Asia sector of the Arctic Ocean.

The branch **clean2020v01_NScorr** stores the scripts for the extra corrections applied in the Nordic Seas boxes as described in the MOCCA report (removal of profiles in fjords, source values changes, and removal of and outliers based on time series of interpolated salinity in the deep basins).

