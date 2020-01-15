Welcome to the LLRHiggsTauTau wiki!

The LLRHiggsTauTau framework is shared by the two LLR HTauTau-related analysis: HH->bbtautau and ttH. 

### General HH->bbtautau info

The ntuples production is divided in two steps:

* The LLRHTauTau framework reads MiniAOD events and store the results in ntuples optimized for the HTauTau analyses, keeping all the useful objects. 

* The [KLUBAnalysis](https://github.com/LLRCMS/KLUBAnalysis) package reads the LLRHiggsTauTau ntuples and stores the results in flat skimmed ntuples, keeping only the objects needed for the HH->bbtautau analysis.

Further documentation can be found [here](https://codimd.web.cern.ch/s/HJM-lQ2AX#).