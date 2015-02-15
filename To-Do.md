* Require that the number of MiniEoR files is the same as the number of ini files in macroeor
* Veto eventsRunTotal < eventsInputStreams in macroeor
* Only transfer runs with some data
* Include checksums in the Tier0 notifications
* Use Python standard library for transfer logging
* Implement config files and command-line arguments for both transfers and bookkeeping
* Servicify http://www.jejik.com/articles/2007/02/a_simple_unix_linux_daemon_in_python/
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
* ~~Honor transfer flag~~