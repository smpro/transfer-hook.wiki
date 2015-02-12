# General 
* 28-30 Jan 2015

# Release Notes
* Use Python to query runinfo for the CMSSW version, HLT key and run key
* Honor the run key (Tier0 transfer on/off)

# Issues
* Mergers were expected to be in the default configuration but they were in the reversed one at the beginning (breakdown of communication)
* Multiple ini-files for tier-transfer-off raise an exception when the hook attempts to over-write the first copy in the scratch area