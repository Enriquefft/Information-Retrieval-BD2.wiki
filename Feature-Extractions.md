# Feature Extraction in Music Analysis

Feature extraction in music analysis involves the use of mathematical techniques to transform the raw audio data into a set of features that capture the important characteristics of the music. These features are then used as input for machine learning algorithms to perform tasks such as music genre classification, mood prediction, and music recommendation.


## How is music or sound represented?

Music is a complex phenomenon that involves the combination of various elements such as pitch, rhythm, harmony, and in particular, frequency. The wave which conforms a sound is called an audio signal, in physics, they are often represented as periodic(not in music), stationary and continuos. Aditionally, music is often conformed by multiple audio signals interlaced, each with its own frequency. However, machines by design are unable to undrstand or process continuous data, so the sound signals must how through a process for them to be 
 are captured in the raw audio data, which is a time-series representation of the sound pressure level of the audio signal over time. However, this raw data is not easily interpretable by machines, therefore they need to be procesesed before being analyzed. This proces often consists of 2 steps. First, the sound waves are discretized by taking samples rates, each second a series of samples are taken which then are used to construct the discrete wave. Second, the audio can be transformed into the time-frequency domain using the Short-Time Fourier Transform (STFT) this is important because the features we will be able to extract will depend on this 2 domains, even though this method is not always used.

### Time domain

This domain focuses on the characteristics of the audio signal(s) over time, in practice, they can be percieved as the beat, the amplitude (sound variations), etc. Overall, its what describes music as a non-periodic sound, giving it its uniqueness.

### Frequency domain

The frequency domain focuses on the frecuency of the STFT, which represents the spectrum,even thought its harder to describe what it represents on a music by ear, it is very usefull to describe the amplitudes and fercuencies of a song. Some of the features it represents are the melody, harmony, instrumentalness, danceablity (parcialy), etc.

Bellow we can see how diferent songs spectrums behave.
![7 rings spectrogram](https://raw.githubusercontent.com/Enriquefft/Information-Retrieval-BD2/main/images/7%20Rings.png)
![my favourite things spectrogram](https://raw.githubusercontent.com/Enriquefft/Information-Retrieval-BD2/main/images/7%20Rings.png)
![Tumba la casa spectrogram](https://raw.githubusercontent.com/Enriquefft/Information-Retrieval-BD2/main/images/7%20Rings.png)

## Feature Categories and Techniques

There are several categories of features that can be extracted from music, each with different techniques for extraction. Some of the categories include:

1. **Pitch Features**: These features capture the melody or harmony of the music. Techniques for extraction include Mel Frequency Cepstral Coefficients (MFCC) and Chroma Features.

2. **Spectral Features**: These features capture the spectrum of the music, which includes the distribution of frequencies in the music. Techniques for extraction include Spectral Contrast and Spectral Centroid.

3. **Rhythm Features**: These features capture the rhythm or beat of the music. Techniques for extraction include Zero Crossing Rate and Onset Strength.

4. **Harmonic Features**: These features capture the harmonic structure of the music. Techniques for extraction include Harmonic Spectrum and Tonal Centroid.

## MFCC and Chroma Features

MFCCs are a type of spectral feature that capture the spectral envelope of the music. They are widely used in speech and music processing due to their ability to capture the shape of the spectrum over time. The MFCCs are calculated by taking the Discrete Cosine Transform (DCT) of the power spectrum of the music, and then taking the logarithm of the result. This results in a set of coefficients that capture the shape of the spectrum over time.

Chroma Features, on the other hand, are a type of pitch feature that capture the distribution of pitches in the music. They are calculated by projecting the power spectrum of the music onto a set of 12 bins that represent the 12 semitones of the chromatic scale. This results in a set of coefficients that capture the distribution of pitches in the music over time.

## Choices of Features

The choice of features to extract depends on the specific task that is being performed. For example, if the task is to classify the genre of the music, then pitch features such as MFCCs and Chroma Features might be chosen because they capture the melody and harmony of the music, which are important characteristics of music genre.

On the other hand, if the task is to analyze the rhythm of the music, then rhythm features such as Zero Crossing Rate and Onset Strength might be chosen because they capture the beat and rhythm of the music.

## Conclusion

Feature extraction is a crucial step in music analysis and is used to transform the raw audio data into a more understandable format. The choice of features to extract depends on the specific task that is being performed. By understanding the theory behind music and the techniques for feature extraction, one can effectively use these features to perform tasks such as music genre classification, mood prediction, and music recommendation.

## Sources

- [ ] MUUSIKATEABE OTSINGUS, T. E. (n.d.). FEATURE EXTRACTION TECHNIQUES IN MUSIC INFORMATION RETRIEVAL.
