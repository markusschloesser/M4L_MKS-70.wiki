info bits

Edit Buffer request (works from 4.19 and up):
f0 41 3d 00 24 02 01 07 f7

device replies with 6 messages:
1. Patch Number (8th byte is the number):  f0 41 34 00 24 30 01 **00** 00 f7
2. Patch params
3. Tone Upper (01) number (8th byte is the number):  f0 41 34 00 24 20 01 **52** 00 f7
4. Tone Upper params
5. Tone Lower number (02) (8th byte is the number):  f0 41 34 00 24 20 02 **26** 00 f7
6. Tone Lower params


IPR and APR messages for v3 and v4 are different for TONES, or PATCH they are the same. 
v4 accepts v3 IPR for compatibility reason

difference between v3 and v4:

F0 41 36 ... is v3

F0 41 39 ... is v4



