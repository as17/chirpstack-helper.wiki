# Helper function to Chirpstack
I love [Chirpstack](https://www.chirpstack.io) which has been developped and is actively maintained by Orne Brocaar. This is a wonderful IoT-All-In-One-Platform for handling IoT data. Chirpstack gives you the opportunity to program a payload decoder. Unfortunately there are some neat functions missing one could really use when handling byte/bits etc. The package that Chirpstack uses is [otto by Robert Krimen](https://github.com/robertkrimen/otto)  - you can find the manual [here](https://godoc.org/github.com/robertkrimen/otto).

The library's main focus is on relying most basic functions of javascripts rather than being neat. Since I am not really into bitwise operations - this is what comes out of it.

I am using several functions myself in order to handle correct decoding.

## Functions in this library

### dec2bin8(oneByte)

`
function dec2bin8(dec){
    var r='00000000';
    r=r.split("");
    var b=(dec >>> 0).toString(2);
    for (var i=0;i<b.length;i++){
    	r[(8-b.length)+i]=b[i];
    }
    return r.join("");
}`

### IEEE754_8BytesToFloat32(byteArray,inputTypeLittleEndian)
This function uses the nice algorithm described in [Wikipedia](https://de.wikipedia.org/wiki/IEEE_754)
`
function IEEE754_8BytesToFloat32(byteArray,inputTypeLittleEndian){
    if (inputTypeLittleEndian!=1){
        byteArray=byteArray.reverse();
    }
    var arr_bits=''; //contains the bitwise information as string. e.g. '01000100100100100'
    for (i=0;i<byteArray.length;i++){
        arr_bits=arr_bits+dec2bin8(byteArray[i]);
    }
    var signum=arr_bits[0];
    var exponent=parseInt(arr_bits.substr(1,8),2)-127;
    var value=Math.pow(-1,signum);
    var tmp_binary=arr_bits.substr(8+1,arr_bits.length);
    var tmp=1;
    for (var i=0;i<tmp_binary.length;i++){
        tmp=tmp+tmp_binary[i]*Math.pow(2,-(i+1));
    }
    return value*Math.pow(2,exponent)*tmp;
}
`