Open a terminal.

```
./tciscan
```

Without parameters you get a quick help:

```
tciscan v0.0.4 la3qma@aprs.la
Usage: tciscan -addr string -delay int -scantype int -squelch int -filename string
  -addr string
    	http service address (default "localhost:40001")
  -delay int
    	Delaytime in seconds (default 4)
  -filename string
    	filename
  -scantype int
    	1: when signal dissapears
    	2: after delay
    	3: if signal dissapears after delay time
    	4: when no signal for delay time (default 1)
  -squelch int
    	Squelch threshold in dB from -140 to 0 (default -30)
```

To start:

```
./tciscan -scantype 1 -squelch -70
```

This starts scanning when signal is below -70