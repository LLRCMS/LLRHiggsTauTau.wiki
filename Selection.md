This is a description of the analyzer configuration:

APPLYMUCORR=False (disabled while waiting for run2 corrections)  
APPLYELECORR="Paper" (ECAL regression, energy regression type =2, no combination, no calibration as in 2014 papers, change to "None" to disable)  
APPLYFSR=False If enabled, associates the highest pt gamma to the corresponding lepton (mu/e). No recomputation of ISO is performed  
TAUDISCRIMINATOR="byIsolationMVA3oldDMwoLTraw"   
MUCUT="(isGlobalMuon || (isTrackerMuon && numberOfMatches>0)) && pt>8"  
ELECUT="userFloat('missingHit')<=1 && pt>10"#"gsfTrack.hitPattern().numberOfHits(HitPattern::MISSING_INNER_HITS)<=1 && pt>10"  
TAUCUT="pt>15"  
JETCUT="pt>15"  
LLCUT="mass>0" (cuts on the pairs)  

Enabled Triggers:  
    "HLT_IsoMu17_eta2p1_LooseIsoPFTau20_v1",  
    "HLT_IsoMu17_eta2p1_v1",  
    "HLT_IsoMu17_eta2p1_MediumIsoPFTau40_Trk1_eta2p1_Reg_v1",  
    "HLT_IsoMu17_eta2p1_LooseIsoPFTau20_SingleL1_v1",  
    "HLT_IsoMu24_eta2p1_IterTrk01_v1",  
    "HLT_IsoMu24_eta2p1_IterTrk02_v1",  
    "HLT_IsoMu24_eta2p1_IterTrk02_LooseIsoPFTau20_v1",  
    "HLT_Ele22_eta2p1_WP85_Gsf_LooseIsoPFTau20_v1",  
    "HLT_Ele32_eta2p1_WP85_Gsf_v1",  
    "HLT_Ele32_eta2p1_WP85_Gsf_LooseIsoPFTau20_v1",  
    "HLT_LooseIsoPFTau50_Trk30_eta2p1_MET120_v1",  
    "HLT_IsoMu16_eta2p1_CaloMET30_LooseIsoPFTau50_Trk30_eta2p1_v1",  
    "HLT_IsoMu16_eta2p1_CaloMET30_v1",  
    "HLT_Mu16_eta2p1_CaloMET30_v1",  
    "HLT_LooseIsoPFTau50_Trk30_eta2p1_v1",  
    "HLT_DoubleIsoMu17_eta2p1_v1",  
    "HLT_Mu17_TrkIsoVVL_Mu8_TrkIsoVVL_v1",  
    "HLT_Ele27_eta2p1_WP85_Gsf_LooseIsoPFTau20_v1",  
    "HLT_Ele27_eta2p1_WP85_Gsf_v1"