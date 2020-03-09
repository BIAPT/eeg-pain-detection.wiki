# Code Analysis March 09 2020
This is a direct response to issue: [Review the code and document how it behaves #2](https://github.com/BIAPT/eeg-pain-detection/issues/2)

## Initial Thoughts
- The code is in a messy state right now, there are some analysis that are totally useless as they were used as stepping stone for the more useful ones. Because the experiments are numbered though it's difficult to know which experiment should be run in which order.
- There are figures that are littering the codebase, they should be removed and put in another folder (since it's small media file we can still leave them in the repository)
- The plotting part of the code where we have to reorder the wPLI matrix should happen automatically without having to run a different experiment.
- The essence of the experiment should be distilled out of the experiment and merged into a higher level experiment that will do what each of the individual ones are doing. The experiment were created in chronological order so that only mean that we are separating them because at the time of writing experiment_N-1 we didn't knew about experiment_N.

# TODO:
- Find a folder structure to make it easier to know which experiments are not relevant any more and which one are.
- Find a folder structure for the results of experiments, this include raw .fig figures, notes, small pieces of data.
- Add reordering capabilities to NeuroAlgo so that we can use it to reorder wPLI matrices in other projects.
- Merge all the experiment that generate a useful output together (generation of feature per participants and generation of plots)