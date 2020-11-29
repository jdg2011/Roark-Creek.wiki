Roark Creek is a stream cipher, meaning plaintext is encrypted one character at a time, and its hashing is based on previously encrypted text.

The protocol has two mostly identical parts, or sequences, nicknamed downstream and upstream.

### Initialisation
When Roark Creek accepts a valid key, it defines several variables that will be used in downstream and upstream...

### Downstream
The downstream protocol takes the first character in the plaintext and calculates a hash for it using the established seed values...

### Upstream
The upstream protocol acts essentially the same way as downstream, except that it starts at the end of the input instead of the beginning and works its way to the start. That means its output is the reversed form of the downstream output.