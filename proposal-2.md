# Project draft (one page, due Thu Nov 12)

**Title:** Finding groups of stars with graphs

**Menu option** (or "my own idea, cleared with the instructor"): My own idea

**Working with** (names, or "alone"): Alone

**The base version.** I treat the 288,233 stars within 100 pc of the Sun from the Gaia Catalogue of Nearby Stars (Gaia Collaboration 2021) as a network: each star is a node, and two stars are linked if they are closer than 1.22 pc. Groups of linked stars (connected components) are compared with the same network built on randomly placed points, to tell real groups from chance. Without being told where to look, the largest groups match the Hyades (47 pc) and Coma Berenices (85 pc) clusters at their published distances. The base version produces a table of the largest groups, a scan of group size against linking length for real and random points, and a sky map of the groups.

**The extension.** I will add each star's proper motion (how fast it moves across the sky, in two directions), so that two stars are only linked if they are close in space AND moving in the same direction: a 5D network. Two stars are linked if they are closer than the linking length and their proper motions differ by less than a motion limit. The idea is to remove stars that are just passing through a cluster. For the Hyades and Coma Berenices, the notebook will print how many of their 3D members stay in and how many drop out, and check that these groups are bigger than any group that appears when the stars' motions are randomly shuffled between them. Then I will use the same 5D network to look for the Hyades' stream (its tidal tails): stars that have escaped from the cluster but still move in almost the same direction. With a longer linking length, the motion limit keeps unrelated stars out, so chains of stars moving like the Hyades can reach out beyond the cluster's core. The notebook will print how many stars join the Hyades group outside its core and plot where they are.

**What the finished thing will do.** The notebook will build a 5D network of the 288,233 stars from their positions and proper motions. For the Hyades and Coma Berenices, it will print how many of their 3D members stay in and how many drop out, and check that these groups are bigger than any group that appears when the stars' motions are randomly shuffled between them. With a longer linking length, it will print how many stars join the Hyades group outside its core (the stream) and plot where they are.

**What could go wrong.** The step I am least sure about is choosing the motion limit, because it decides which stars count as moving together. I will find out early by plotting the proper motions of the Hyades stars first: if they form one tight blob, its width gives the limit; if not, I will rethink before building the 5D network. Making the 5D network and understanding proper motion will also be hard. For the stream, the stars are spread thinly, and over a large area of sky their proper motions shift even though they move together, so one motion limit may not fit them all; I will check this on the proper-motion plot, and converting proper motions to speeds in km/s may help.

**How you will know it works.**
- Sample: the cut (M_G < 15, d < 100 pc) gives 288,233 stars, and the distance vs absolute magnitude plot fills the whole 100 pc range for M_G < 15.
- 3D network: real stars form much bigger groups than random points, and the largest groups sit at the published distances of the Hyades and Coma Berenices.
- Linking length: the groups exist at every linking length from 0.3R to 0.7R and grow steadily, so they don't depend on one choice.
- Proper motions: the Hyades stars form one main blob on the proper-motion plot, with a few outliers.
- 5D network: most Hyades and Coma Berenices members stay in, and the stars that drop out are the outliers on the proper-motion plot. With shuffled motions, the groups fall apart.
- Stream: the extra stars outside the core lie in two tails on opposite sides of the cluster, not scattered in every direction, and they disappear when the motions are shuffled.

**Tools from class.** Python in a Jupyter notebook; NumPy and pandas; SciPy (k-d tree to find close pairs, connected components to find groups); Matplotlib; for loops, functions and if/else; git; Claude Code.

**Plan by week.** Week of Nov 16: finish the base (find the linking length where the Hyades pieces merge; repeat the random comparison with about 10 seeds), add proper motions and plot them for the Hyades and the whole sample; ready for the oral. Week of Nov 23: choose the motion limit, build the 5D network, compare kept vs dropped stars for the Hyades and Coma Berenices. Week of Nov 30: shuffle check, then search for the stream with a longer linking length. Week of Dec 7: final figures, report and AI-use log (due Dec 9).

Photos of my handwritten planning are attached (two pages).
