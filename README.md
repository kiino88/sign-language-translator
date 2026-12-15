# Signa | Sign Language Translator

**[Try Signa in your browser →](https://kiino88.github.io/sign-language-translator/)**

Select **Start translating** and allow camera access. When **Ready** appears, sign one word at a time. Signa displays the word in English or Arabic.

You can also use **Text/Voice → Sign** to look up a sign without a camera. Try typing **Help** and selecting **Show sign**.

## Supported vocabulary

| English | العربية |
| --- | --- |
| Hello | مرحباً |
| Help | مساعدة |
| Hurt | يؤلمني |
| No | لا |
| Please | من فضلك |
| Stomach | معدة |
| Thanks | شكراً |
| Yes | نعم |

## About the project

Team Methodon built Signa for **MEDATHON 2026**, a healthcare competition organized by the Saudi Youth Healthcare Forum. Our team reached the **Top 200**.

## Training the model

I performed each of the eight signs 20 times, collecting **160 labeled motion sequences** from one signer. OpenCV captured the webcam frames and MediaPipe tracked hand, pose and face landmarks. The recorder saved numerical features for each example in a NumPy file.

The preprocessing code trims frames without visible hands at the beginning and end of a sign. It measures hand shape relative to the wrist and uses shoulder width to account for distance from the camera. Each example becomes a sequence of 60 steps with 152 features per step.

I trained the classifier in TensorFlow/Keras for 40 epochs with batches of 16. A 32-unit LSTM feeds a 24-unit dense layer and an eight-class softmax output. The training data came from a single signer, so performance on other signers remains unverified.

## How recognition works

The browser tracks landmarks on the hands, face and upper body. It applies the same input scaling used during training and runs the exported model locally to score the eight signs. The interface maps the predicted label to the selected language.


## Scope and limitations

Signa recognizes one sign at a time. It cannot interpret continuous signing or translate full sentences. Arabic and English are text output options for the same set of gestures. The model can misclassify unfamiliar movements, so confirm the intended meaning with the signer. For medical conversations, use a qualified interpreter.

