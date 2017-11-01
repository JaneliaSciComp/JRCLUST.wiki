CUDA code to compute the local density Rho used for [[DPCLUS]]

# Syntax
* jrc3_cuda_rho(float * vrRho1, const float * mrFet12, const int * viiSpk12_ord, const int *  vnConst, const float dc2)

# Input
* mrFet12: feature matrix (nC x n12: single)
* viiSpk12_ord: Temporal order of spikes (n12 x 1: int32)
* vnConst: [n1, n12, nC, dn_max, fDc_spk]
    * n1: number of spikes to compute rho
    * n12: total number of spikes
    * nC: number of features
    * dn_max: max. time index difference
    * fDc_spk: Flag to compute dc on fly. Set to 0 if you supplied dc2.
* dc2: Distance cut-off squared (single)

# Output
* vrRho1: local density (n1 x 1: single)
