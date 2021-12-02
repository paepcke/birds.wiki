# Bird Call Identification Under Noisy Conditions

## Power Curves
**Idea:** for each frame in spectrogram, select one representative power value. It could be the max, median, etc. Successive frames along the time of the call generate a sequence of frequencies.

![image](https://user-images.githubusercontent.com/622252/144501034-60418c07-145b-4105-91c7-ec24da63a459.png)

**Outcome:** failed because too much information was lost:

From Tableau file powerResultProbabilities: the Y axis is probabilities, X is time. Orange is ground truth call occurs. Blue: ground truth no call.

![Probabilities are Spread](https://user-images.githubusercontent.com/622252/144501297-2bad8016-bcac-4880-a288-a76cbe19b012.png)

