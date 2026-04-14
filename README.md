# GP Practice And PCN Clusters

## Dataset Structure

### Practice Clusters

`datasets/practice_clusters.csv` has one row per practice with:

- `practice_name`
- `practice_code`
- `cluster_name`
- `cluster_number`

The practice file uses the current refined 6-cluster practice set, but `cluster_number` follows the warehouse numeric mapping from `0` to `5`.

### PCN Clusters

`datasets/pcn_clusters.csv` has one row per PCN with:

- `pcn_name`
- `pcn_code`
- `cluster_name`
- `cluster_number`

The PCN file uses the current 4-cluster PCN set.

## How The Clusters Were Formed

### Plain English

The clusters group together practices and PCNs that serve similar kinds of registered populations.

They were formed by looking at:

- the share of patients in each 5-year age band
- the share of patients who are female

So, for example, organisations with relatively young populations tend to cluster with other young-population organisations, while organisations with older populations tend to cluster with other older-population organisations.

This means the clusters are intended to be peer groups based on population shape, not judgments about quality or performance.

### Technical Summary

The source was the March 1, 2026 registered-patient extract.

For both practice level and PCN level, the clustering used:

- 20 quinary age-share features
- 1 female-share feature
- standardized inputs
- `k`-means clustering

At practice level:

- one row was built per practice
- practices with fewer than 500 patients were excluded
- practices whose ODS code starts with `Y` were excluded
- the broad mainstream cluster was then split into three sub-clusters
- the current published practice set is the refined 6-cluster solution

At PCN level:

- practices were first rolled up into one row per PCN
- PCNs with fewer than 500 patients were excluded
- missing or unallocated PCN buckets were excluded
- the current published PCN set remains the 4-cluster solution

Context such as deprivation and urban/rural type was used after the base population clustering to refine the current 6-cluster practice set.

## Cluster Names

### Practice Cluster Mapping

- `0`: `Student and young urban`
- `1`: `Young urban families`
- `2`: `Less-deprived urban mixed-age communities`
- `3`: `More-deprived mixed-age communities`
- `4`: `Town and small-city mixed-age communities`
- `5`: `Older towns and villages`

### PCN Cluster Mapping

- `0`: `Mixed mainstream communities`
- `1`: `Young urban families`
- `2`: `Student and young urban`
- `3`: `Older towns and villages`
