# Welcome to the transfer-hook wiki!

## Mid-week Global Run 9
8-12 Dec 2014

Issues
* CopyManager machine crippled by OM killer
* CMSSW version from run info DB fails to be retrieved -> UNKNOWN
* Run closure preceding merging of empty files leads to an cx_Oracle.IntegrityError exception thrown in the transfers when they attempt to insert the lumi section record already inserted by the EOR bookkeeping. FIXME: Hot patch is prone to inconsistency when this happens for non-empty lumis 
* Obsorve "lumi bubbles" in closed runs
