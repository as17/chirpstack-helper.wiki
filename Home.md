# Helper function to Chirpstack
I love [Chirpstack](https://www.chirpstack.io) which has been developped and is actively maintained by Orne Brocaar. This is a wonderful IoT-All-In-One-Platform for handling IoT data. Chirpstack gives you the opportunity to program a payload decoder. Unfortunately there are some neat functions missing one could really use when handling byte/bits etc. The package that Chirpstack uses is [otto by Robert Krimen](https://github.com/robertkrimen/otto)  - you can find the manual [here](https://godoc.org/github.com/robertkrimen/otto).

The library's main focus is on relying most basic functions of javascripts rather than being neat. Since I am not really into bitwise operations - this is what comes out of it.

I am using several functions myself in order to handle correct decoding.

## Functions in this library

### dec2bin8(oneByte)
unsigned integer <255 -->8-bit-byte.


### IEEE754_8BytesToFloat32(byteArray,inputTypeLittleEndian)
This function uses the nice algorithm described in [Wikipedia](https://de.wikipedia.org/wiki/IEEE_754)
