First of all, you need to pick a part of memory for a VidBuffer. It's a buffer that will be the copied to it's own window (or the entire shell window if it gets launched from it), so it's the entire UI of the program.

Secondly, you need to pick a place for the keypresses. The kernel will send keypresses to a place in memory that the program specified.