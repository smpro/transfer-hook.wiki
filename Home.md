# Welcome to the transfer-hook wiki!
## Mid-Week Global Run 10
28-30 Jan 2015

Release Notes
* Use Python to query runinfo for the CMSSW version, HLT key and run key
* Honor the run key (Tier0 transfer on/off)

Issues
* Mergers were expected to be in the default configuration but they were in the reversed one at the beginning (breakdown of communication)

## Mid-Week Global Run 9
8-12 Dec 2014

Priorities
* Try to plug in trigger scalers
* Investigate open run 231027 that needs to be processed with priority
* Use judgement to debug other open issues
* Implement to-do items

Issues
* CopyManager machine crippled by OM killer (fixed)
* CMSSW version from run info DB fails to be retrieved -> UNKNOWN
* Run closure preceding merging of empty files leads to an cx_Oracle.IntegrityError exception thrown in the transfers when they attempt to insert the lumi section record already inserted by the EOR bookkeeping. FIXME: Hot patch is prone to inconsistency when this happens for non-empty lumis 
* Observe "lumi bubbles" in closed runs
* There are spurious EoLS records (missing bookkeeping for some files?) for runs 2310{87,91,93}.
* Runs 231024, 231027, 231091, 231093, 231120 are not being processed by T0.
* Runs sometimes do not get closed because the open run record is missing
* The insertion of HLT scalars in the DB fails because of a missing record the parent table hlt_supervisor_lumisections_v3, run-1 code is at https://svnweb.cern.ch/trac/rcms/browser/functionmanagers/daq/trunk/daq/hlts/src/rcms/fm/app/hltdbacc/Hltdbacc.java
* It seems that runs are sometimes not opened and then the update statement to close them fails.
* Some runs never reach the full completeness condition:
    * 231285 - eventsTotalRun = 6225, eventsInputBUs = eventsInputFUs = 6224, eventsStreamInput = 3660 (all 6 streams). It seems that this run had 2 lumis and only 1 got merged. The mergeMacro open area contains the files for the 2nd lumi.
    * 231309 - JSON: ``{"isComplete": false, "eventsInputBUs": 1077971, "eventsStreamInput": {"streamTrackerCalibration": [8843], "streamExpressCosmics": [43222], "streamNanoDST": [45562], "streamA": [68661], "streamCalibration": [45562], "streamRPCMON": [31829]}, "numberBoLSFiles": 64, "eventsTotalRun": 1077971, "eventsStreamBadInput": {}, "numberMiniEoRFiles": 4, "eventsInputFUs": 1077971}
``
    * 231530 - JSON: ``{"isComplete": false, "eventsInputBUs": 211608, "eventsStreamInput": {"streamTrackerCalibration": [210146], "streamExpressCosmics": [210146], "streamNanoDST": [210146], "streamA": [210146], "streamCalibration": [210146], "streamRPCMON": [210146]}, "numberBoLSFiles": 0, "eventsTotalRun": 211613, "eventsStreamBadInput": {}, "numberMiniEoRFiles": 4, "eventsInputFUs": 211608}``
    * 231562 - JSON: ``{"isComplete": false, "eventsInputBUs": 167176, "eventsStreamInput": {"streamTrackerCalibration": [165751], "streamExpressCosmics": [165751], "streamNanoDST": [165751], "streamA": [165751], "streamRPCMON": [165751], "streamCalibration": [165751]}, "numberBoLSFiles": 0, "eventsTotalRun": 167177, "eventsStreamBadInput": {}, "numberMiniEoRFiles": 4, "eventsInputFUs": 167176}``

To-do
* Honor transfer flag
* Include checksums in the Tier0 notifications
* Use Python standard library for transfer logging
* Implement config files and command-line arguments for both transfers and bookkeeping
* Servicify
* Package
* Manage
* Castor -> EOS
* Clean successfully transferred and handled files
* Handle ErrorStream and EventDisplay
* Handle various destinations (DQM, ECAL, EventDisplay, scratch, null)
* Merge watchAndInject and eor into a single process
    * simpler, possible
    * will prevent inconsistencies due to both of them trying to do the same thing simultaneously
* Reduce logging verbosity of watchAndInject
* Use pyconfig for configuration

Release Notes
* Bookkeeping is fully automated
* Open run notifications are sent to Tier0
* CMSSW version is almost automated
* Transfer flag is almost honored
* Trigger scalers are almost monitored
* Added protection in bookkeeper against IntegrityError exception due to a lumi record insertion by the transfers after the eor inspected the jsn files
* Added protection in watchAndInject against IntegrityError exception during a lumi record insertion due to jsn files with zero processed events arriving after run closure.
* Added protection in bookkeeper against failure to close run when the run was never opened.
* Transferred 12738 lumisections across ca. 5 streams.

