# Warehouse preparedness under uncertain demand

Optimization inputs for *Mobilizing Commercial Warehouses for Emergency Preparedness: A Reputation-Aware Two-Stage Stochastic Programming Approach*

## Download the data

Open **Releases**, select **v1.0.0** and expand **Assets**. Download either or both named ZIP files. GitHub also generates source archives containing the repository documentation. Those archives omit the data attachments.

| Release asset | Contents | R4 exhibits |
|---|---|---|
| `Omega_R4_Beijing_Inputs.zip` | Seven CSV tables with final parameters, unit freight costs, simulated joint demand and three sampling designs | Tables 6–8, C.1, C.2 and S1.1 |
| `Omega_R4_Synthetic_Inputs.zip` | 222 synthetic instances in numeric NPZ or JSON format and a catalog of experiment groups | Tables 2–5 and S2.1–S2.6, Figure S2.1 |

Compare each downloaded ZIP with the corresponding entry in [SHA256SUMS](SHA256SUMS). Each archive also includes its own README, data dictionary and file checksums.

## Use the inputs

For Beijing, read the parameters and unit transport costs in the same facility order as the joint demand columns. For the paired experiments, sample complete rows using the supplied IDs. For five-fold evaluation, follow the recorded assignments. For the fixed-plan test, read each source ID in its own facility column. The three designs use different samples.

For the synthetic experiments, open `instances.csv` and select the appropriate group or flag. A network can belong to several comparisons. Each file already contains the final input arrays.

## Scope of version 1.0.0

These data support independent implementation of the methods described in the paper. The authors release model inputs and sampling assignments only. They exclude code, output files, solver logs and facility decisions. The original timing measurements and fixed evaluation points for Table 5 cannot be recovered from this release alone.

Beijing facility labels and ordering have been changed. The original locations, assignment records, population and housing prices are excluded. The original sources’ precise versions and redistribution terms could not be verified. The processed parameters retain their numerical precision, and facility characteristics may still be distinguishable.

When referring to the inputs, cite the associated study and use the versioned release link.
