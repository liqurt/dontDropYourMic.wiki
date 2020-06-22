# Abstract
Author : [Min Yeong Kim](https://github.com/MinyeongKim), [Seung Il Yoon](https://github.com/liqurt)

Purpose : Recommendation for song which is good to sing

Organization : Software department of Gachon University

Date : 2019-03


# Motivation
![슬라이드4](https://user-images.githubusercontent.com/32475904/85275692-a480a600-b4bb-11ea-8500-c3bf8a6a28c6.PNG)
I love playing in 'No-rae-bang' But I don't know what to sing. Because I am ignorant about my vocal range and color. The songs on the popular charts were mostly on streaming sites, not for me. Most music applications have recommended good songs to listen to.

# Architecture
Recording - Detect Range - Networking(with recorded voice) - Return similar voice color - Recommendation

# Installation environment
## Android
1. Permission about Internet, recording, read and write storage required
2. Available from Android SDK v28
3. Used TarsosDSP for pitchDetection
## Server
1. Used librosa for voice color comparison

# Example Code
[Range : recording](https://github.com/liqurt/dontDropYourMic/blob/master/app/src/main/java/ysi/gachon/ddym/recording.java)

[Color : detection](https://github.com/liqurt/dontDropYourMic/blob/master/MFCC%20comparison.py)

[General : searching](https://github.com/liqurt/dontDropYourMic/blob/master/app/src/main/java/ysi/gachon/ddym/MainActivity.java)

[General : networking](https://github.com/liqurt/dontDropYourMic/blob/master/server.py)