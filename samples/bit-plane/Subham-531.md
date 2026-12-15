Technique: bit-plane (blue channel LSB plane)
I drew an original gradient image with a circle and rectangle using Pillow.
I converted the flag to bits and stored one bit in the least significant bit of the blue channel of the first pixels, so the picture looks unchanged.
To recover it, I read the blue LSBs in order, grouped them into bytes, and got the exact flag back.
