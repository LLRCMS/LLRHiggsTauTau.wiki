test over 50K events (one MINIAOD file): [ROOTfile](http://gortona.web.cern.ch/gortona/HTauTau/Framework/HTauTauAnalysis.root)

TrigReport ---------- Module Summary ------------  
TrigReport    Visited        Run     Passed     Failed      Error Name  
TrigReport      49598      49598       7587      42011          0 hltFilterDiMu  
TrigReport      49598      49598      49597          1          0 goodPrimaryVertices  
...  
TrigReport      49598      49598      49598          0          0 HTauTauTree  


TimeReport ---------- Module Summary ---[sec]----  
TimeReport             per event        per module-run      per module-visit   
TimeReport        CPU       Real        CPU       Real        CPU       Real Name  
TimeReport   0.000028   0.000030   0.000028   0.000030   0.000028   0.000030 TriggerResults  
TimeReport   0.000013   0.000014   0.000013   0.000014   0.000013   0.000014 hltFilterDiMu  
TimeReport   0.000129   0.000130   0.000129   0.000130   0.000129   0.000130 goodPrimaryVertices  
TimeReport   0.000053   0.000055   0.000053   0.000055   0.000053   0.000055 cleanedMu  
TimeReport   0.000025   0.000026   0.000025   0.000026   0.000025   0.000026 bareSoftMuons  
TimeReport   0.000030   0.000033   0.000030   0.000033   0.000030   0.000033 softMuons  
TimeReport   0.000024   0.000025   0.000024   0.000025   0.000024   0.000025 bareSoftElectrons  
TimeReport   0.000119   0.000128   0.000119   0.000128   0.000119   0.000128 softElectrons  
TimeReport   0.000022   0.000025   0.000022   0.000025   0.000022   0.000025 cleanSoftElectrons  
TimeReport   0.000023   0.000025   0.000023   0.000025   0.000023   0.000025 bareTaus  
TimeReport   0.000048   0.000049   0.000048   0.000049   0.000048   0.000049 softTaus  
TimeReport   0.000038   0.000039   0.000038   0.000039   0.000038   0.000039 softLeptons  
TimeReport   0.000041   0.000042   0.000041   0.000042   0.000041   0.000042 barellCand  
TimeReport   0.000034   0.000036   0.000034   0.000036   0.000034   0.000036 jets  
**TimeReport   1.445298   1.445519   1.445298   1.445519   1.445298   1.445519 SVllCand  **
TimeReport   0.000297   0.000301   0.000297   0.000301   0.000297   0.000301 HTauTauTree  
TimeReport        CPU       Real        CPU       Real        CPU       Real Name  
TimeReport             per event        per module-run      per module-visit   

MINIAOD file size: 1.2 GB  
Output file size: 13MB  

22253 Pairs out of 49957 events (0.45 pairs/ev) with current selection (8.12.2014)  
9615 Pairs out of the 7587 events (1.3 pairs/ev) with good trigger   

Issues:  
* Most (80%) of muon have the wrong mass (139.57 instead of 104.7)
* Several e have mass<0 (resolution?) 
* Why do I run on all events, instead of only those selected by HLT? I would save a lot of time rejecting the bad trigger events (only 15% events pass trigger).
* (Not a bug, but TBC: how much the size increases when including softLeptons as reco::Candidate?=>modify the code as well to create the branch when flag is true)
* Should we use pat::MET.sumEt() and pat::MET::phi() or  pat::MET.corSumEt() and pat::MET::uncorrectedphi()?
* dz for tau (see tauFiller): secondary vertex pointer is 0 even if the hasSecondaryVertex flag is true