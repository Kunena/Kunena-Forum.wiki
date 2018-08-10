A full install on an IPC includes two debian (ubuntu) packages.  But you can generally patch the DAQ Engine with two binary files.

The binary files used for the update might be found in a directory like, `/mnt/builds1/customers/Materialise/daqengine-3.1.3.1`.  Use this procedure:

1. Copy the two files to the `/tmp` directory on the IPC.  The files are named `sldaqengine` and `libslinspect.so`.
2. Log in to IPC as user, sigma
3. Ensure that there is not a build in progress.
4. Stop the running DAQ Engine:

`supervisorctl stop sldaqengine`

5. Move the files into place:

```
mv /tmp/sldaqengine /sigma/bin
mv /tmp/libslinspect.so /sigma/lib
```

6. Start the DAQ Engine:

`supervisorctl stop sldaqengine`

7. Observe that the DAQ log is getting spew written to it:

`tail -f /mnt/sigma/log/daq_machine1_{YYYYMMDD}.log`

  Where `{YYYYMMDD}` is the integer representation for the current date on the IPC.

  Spew constantly updates and looks something like this:

```
2018-08-10 21:35:17.479009: <debug> PREBUILD: Incoming chunk times: 4888.83 - 4893.62
2018-08-10 21:35:17.479657: <debug> PREBUILD: samples 244680019
2018-08-10 21:35:19.851044: <debug> PREBUILD: Incoming chunk times: 4893.62 - 4896.03
2018-08-10 21:35:19.851803: <debug> PREBUILD: samples 244800032
```

8.  Another good test would be to activate a test build via the web interface and observe activation messages scroll by in the spew.  Deactivate it afterward because leaving an active test build might confuse our customer.