# Variable Dictionary

## Track level:
- `runN` : Run Number
- `avgmu` : Average mu (pileup)
- `weight` : event weight
- `trkOcc` : track occupancy
- `p` : track momentum
- `pT` : track transverse momentum
- `lep_pT` : transverse momentum of the lepton the track belongs to
- `eta` : track eta
- `phi` : track phi
- `eProbHT` : electron probability from the HT tool
- `nTRThits` : number of TRT hits from the xAOD TrackSummary (precision + tube) (no outliers!) (See below)
- `nTRThitsMan` : number of TRT counted from hit container loop
- `nTRTouts` : number of TRT outliers from the xAOD TrackSummary (outlier hits (outside of straw))
- `nArhits` : number of Argon hits from the xAOD TrackSummary
- `nXehits` : number of Xenon hits from the xAOD TracksSummary
- `nHThitsMan` : number of HT hits counted from hit container iteration
- `nPrechitsMan` : number of precision hits counted from the hit container iteration
- `NhitsdEdx` : number of hits used in dEdx calculation
- `sumToT` : sum of all ToTs (time over thresholds)
- `sumL` : sum of all L's (track L in straw)
- `sumToTsumL` : sumToT divided by sumL (convenience)
- `fAr` : fraction of Ar hits
- `fHTMB` : fraction of high treshold hits
- `PHF` : precision hit fraction (I like saying fraction of precision hits but hey..)

## Hit level
(arrays of length 40, filled to the end with 99999 if needed):
- `hit_bitPattern` : the bit pattern as an unsigned long int
- `hit_HTMB` : if the hit is high threshold
- `hit_gasType` : the hit gasType
- `hit_bec` : barrel (-1/1) or end cap (-2/2)
- `hit_layer` : module layer
- `hit_strawlayer` : layer in the module
- `hit_strawnumber` : straw number
- `hit_drifttime` : drift time (ionization to wire) (in ns)
- `hit_tot` : time over threshold (in ns)
- `hit_T0` : time0 (when the hit goes over low threshold)
- `hit_localTheta` : theta of the straw the hit is in
- `hit_localPhi` : phi of the straw the hit is in
- `hit_HitZ` : Z of the hit
- `hit_HitR`:  R of the hit
- `hit_rTrkWire` : distance between track in straw and the wire in straw
- `hit_L` : length of the track in the straw
- `hit_ZR` : "ZR" calculation

## Description of type of hits

- precision: reco track is inside the straw that has the hit with good residual
- tube: reco track is inside the straw that has the hit with bad residual
- outlier: reco track is outside of the straw by the hit still contributes to the track.

See here for more details: https://twiki.cern.ch/twiki/bin/view/Atlas/TrtSoftwareDefinitions
