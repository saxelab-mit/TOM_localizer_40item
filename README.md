# Saxelab fMRI Theory of Mind Localizer - 40 item

These text stimuli are used to identify brain regions involved in Theory of Mind and social cognition in individual participants by contrasting activation during "false-belief" stories, stories in which characters have incorrect beliefs about the state of the world, with activation during "false-photograph" stories, stories in which a photograph, map or sign depicts a world state that is misleading or outdated. Following each story presentation, participants were then shown a question probing either the representation or reality of some aspect of the story, requiring them to answer either True or False. Therefore, each item has a "story" and "question" phase as seen in the file naming wthin fb-fp_stimuli/, with stories 1-24 being under the "false belief" condition, and 25-48 being under the "false-photo" condition. Additionally, the question phase text files are labeled with either "real" or "rep" to indicate whether they are guaging information about the reality or representation of reality within the story. 

Within a majority of Saxelab projects, only a subset of the total 48 stories were used. The items used in the 40-item version of this localizer (20 false-belief, 20 false-photo) can be found within the fb-fp_stimumli/ folder, and a shorter version of this experiment using the most condition-separable 20 items (10 false-belief, 10 false-photo) can be found in tomloc/. This was established by the item analysis reported in Dodell-Feder et al., 2011 and only takes 10 minutes of scan time (TR = 2s). The mappings between the 40-item and tomloc items can be found in tomloc_fb-fp_mapping.csv.

Note: If you use this localizer stim, please credit David Dodell-Feder, Nicholas Dufour, and Rebecca Saxe.

## CONDITIONS

False-belief (stimulus #1 to 24)

False-photo (stimulus #25 to 48)

## TIMING

The run length can be calculated according to the following:
(blocks per run)*(fixation duration + story duration)+(fixation duration)

The phrases used above are related to the variable values according to the following:
trials per run = trialsPerRun
fixation duration = fixDuration
story duration = storyDur

The default configuration is:
(10 trials per run) * (12 sec fixation + 14 sec story) + (12 sec fixation) =
10 * (12 + 14) + 12 = 272 seconds, 136 ips (given 2 sec TR).


## ADVICE FOR ANALYSIS
We analyze this experiment by modelling each trial as a block with a boxcar lasting 14 seconds, during the whole period from the initial presentation of the story to the end of the question presentation. These boxcars are flanked by non-jittered rest periods of 12 seconds each (the fixation duration in the script). While we have analyzed the statement and question periods separately, we have found that the outcomes are nearly identical, due to the BOLD signal being predominantly due to participants reading and encoding the text, rather than answering the questions.

## Analysis consists of five primary steps:

Motion correction by rigid rotation and translation about the 6 orthogonal axes of motion.
(optional) Normalization to the SPM template.

Smoothing, FWHM, 5 mm smoothing kernel if normalization has been performed, 8 mm otherwise.

Modeling - 
Each condition in each run gets a parameter, a boxcar plot convolved with the standard HRF.
The data is high pass filtered (filter frequency is 128 seconds per cycle)

A simple contrast and a map of t-test t values is produced for analysis in each subject. For localizing the theory of mind network, this is done through a belief-gt-photo contrast. We look for activations thresholded at p < 0.001 (voxelwise) with a minimum extent threshold of 10 contiguous voxels.

Random effects analyses show significant results with n > 10 participants, though it should be evident that the experiment is working after 3 – 5 individuals.
