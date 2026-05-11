/*
adjust LOG_PERIOD_MS to the desired write speed in ms
change MAX_LOG_FILES to set the amt of log files before the logger starts overwriting files
note there is enough char space for up to 999 unique log files
the logger will loop back to 001 and overwrite regardless of this limit if it fails to write a packet; i.e. the SD card is full
logidx.bin file stores the index of the current log file being accessed; strange behavior may occur after power off
due to flush/write timing. Make sure to wait at least one second after ending a power cycle before shutting off to insure the 
index is properly saved. This only really matters if you intend on using the same SD card for the next power cycle, as the logger 
may overwrite the previous lap due to the log index not being properly saved. 
*/
