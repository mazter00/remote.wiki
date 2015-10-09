This is an amazing script written in mIRC Scripting Language. It's a prosject developed for many years - always improving.

Right now it's not working, but with some git magic, I will merge the non-working and a working version so I can continue my work.

However, in 2015 I got the script working again. In mIRC 5.91 which is the old version. The plans to update it to mIRC 6+ still stands.

I have an idea and I will "air" this idea now.

@mpeq8 causes troubles. All the other windows are once-calculated, where @mpeq2 is updating by time - so that happens from time to time. And then we have all the "max values", so all the calculations are corretly in range. But mp3eq8 is another story. It's my tournament window. It was an idea in the old days, where a play streak could or a bad mp3 some points. But as of now, I have disabled the code where it evaluates if the tournament has a winner or not, so it just adds scores in it. A few mp3s has so many tries that it goes over the limit for strings in mIRC.

Interlaced with this, I have an external HD. A Western Digital. It makes noises once in awhile, I suspect the reader header. It works perfectly, eventhough the spin up time can be noticable. The USB-hub I have is not reliable. Sometimes the entire harddrive disappers, and the script removed them from playlist and divs, and most likely mp3hit and mp3skip as well.

So my idea is to disable the tournament system and maybe even rewrite it from scratch. And *retroactively* build a new torunament. With this I mean t4, t8 ... t16384. Then calculates scores from it.

A line form t4 looks like this:

> f:\MP3 - Fra Stig\Music\Stig\[2004] The Greatest Driving Anthems In The World Ever III [128kbps]\CD 2\09-Journey _ Don't Stop Believin'.mp3 ¤ 1 1362009797 ¤ 1 1371677809 ¤ 1 1373401500 ¤ 1 1375369748 ¤ 0.870455 1377808241 ¤ 1 1378595706 ¤ 0.753584 1378715830

In this, I have the full filename, what score and when. If somehow, this mp3 doesn't belong to any div, or even if it was, I could check or merge these values back in to the div-system!

So I'm thinking of write some recursive code, empty the t-files altogether and write a new function that takes ctime from div-system and recreates the t-files. By doing this, I have the complete history. If a files falls out (deleted), I could just create the t-files once again.

By running the script while the external HD fell out, a lot of mp3s got deleted from div-system, and a lot of history with it, but it didn't disappear from the T-system. That's my theory at least.