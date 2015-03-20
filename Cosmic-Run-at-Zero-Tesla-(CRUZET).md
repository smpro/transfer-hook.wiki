# Introduction
* 10 February - 16 March 2015

# Issues - week 7
* Some runs not auto-closed (all weeks)
* Observe lumi bubbles (all weeks)
* Ini-files moved by the transfer hook for tier-transfer-off causing the merger to fail
* Some runs closed with lumicount=0 (added a simple protection and working on a bulletproof protection)
* Run 233886 aparently missing tranfer logs in Tier0 due to CASTOR rfstat problems

# Issues - week 8
* Number of typos and bugs when deploying transfers to ECAL and DQM.

# Issues - week 9
* Observed a bug with transfers to ECAL and DQM - the same file may be submitted for asynchronous copy multiple times if the copy takes longer than the watcher iteration (fixed)
* A new bug introduced fixing the above bug - DQM files were sent to ECAL

# Issues - week 10
* Runs are sometimes not properly opened. This was tracked down to a missing call to the DB connection commit function in cases where in the first iteration over the run folder including some data had no data for streams to be transferred to the Tier0. (fixed - pending validation)
* The offline people are confused by runs with no data, e.g. 236346, *360, *401, *535. They expect trigger scalers in WBM and processing jobs on the Tier0 and are surprised these do not occur.
* The trigger scalars are same times inserted in WBM with a long delay. For instance run 236764 started at 21:23 CET and stopped at 21:49 CET and the trigger scalars were inserted between 22:56 and 23:05 CET, that is with more than an hour and 20 minutes delay.

# Notes - week 11
* For runs with the TIER0_TRANSER_OFF run key, the MiniEoR files are copied to the transfer area were they confuse macroeor.  The macroeor keeps checking if they properly close but they never will because there are no streams copied there.
* watchAndInject.py runs as a service starting with run 237530 

# Notes - week 12 - March 16-18
* Updated the transfer hook to use the log files for new file notifications starting with run 238160 (actually 238159!?). The SM page 1 started working and the Stream rates are being displayed in WBM(!) :-) :+1: 
* The SM page 1 shows inconsistent counts of injected files in the table "Last Runs" for some runs. For run 238243, 5 injected vs 8 transferred, for run 238243, 20 injected vs 25 transferred. The table "LAST SM INSTANCES" is fine.
* Updated the configuration to send the DQMEventDisplay stream to the DQM area on 18 March at 10:17, starting with run 238217.
* The parent service process failed to terminate the watchAndInject and eor processes while updating the configuration above. Sending a terminate signal with `kill -15` didn't kill them either. Had to kill them with `kill -9`.
* Some progress on Puppet but still ongoing.
* Test bed setup but DB hooks need to be handled correctly

# Hypernews Threads
* https://hypernews.cern.ch/HyperNews/CMS/get/smops/807.html