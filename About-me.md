I'm Matt, a high school student in eastern Europe. 

Even before my mom taught me Pascal at 7 I had always tried to make an OS: making folders, giving them apropre
ate icons, but until I learned programming I always felt that disconect from the computers internals. 

After I learned Pascal I tried my best at making a wrapper for windows - writing a program that I could write stuff into and it would do something on the computer. After a while I lost interest, because it still felt very disconected.

In sixth grade I my IT teacher hosted programming lessons with scratch. I beat past everyone else by a ton. I even managed to make a mineature os inside of it. After noticing this, my IT teacher told me about python. I sort of laughed an said I'd try it, but at the time I had started using Unity, and thus was learning C#.

After the high of learning C# wore off, I was looking for another language to try. At the time I was watching CodeBullet. I looked up one of tge programs he used, and noticed that it was mainly used for python. I immediatly started to learn python, tried and failed to make a game with pygame, tried and failed to make a camera recording app with pygame.
At this point I was at eigth grade, and decided to take a break from programming. One year later I decided to make an OS. I followed a tutorial to make an os in assembly. That failed because BIOS could not read the disk (believe me, I had tried everything, from StackOverflow to OSDev wiki, yet the QEMU BIOS would not read the secind sector of the disk, and there was not even an error code, it was literaly ah = 00h and yet CF = 1).

Afterwards I had tried to make a game in Unity along with one of the friends I made in high school, but we both lost interest.

After that I had decided to try OSDev again. Found a different tutorial, followed it. It worked. That's how the first version of FlameOS came to be.

Afterwards I saw, that into that mess of an OS I could probably never put in ATA support, as that would probably take more time to implement than the ammount of time left until the universe experiences heat death, so I decided to rewrite the kernel into a mostly filesystem based approach, but that got boring fast after I implemented the terminal, so I decided to take a different approach yet again, taking barely any code with me, into a 50/50 split between monolithic and micro kernel. This kernel is the one I'm cuffently working on.