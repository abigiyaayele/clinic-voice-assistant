# Clinic voice assistant

Ask a clinic's front desk a question out loud, and a voice answers. It works in English, with Amharic as an experiment.

This joins my two earlier projects to a ready-made voice:

- [clinic-assistant-llama](https://github.com/abigiyaayele/clinic-assistant-llama): Llama 3.2 1B, fine-tuned with LoRA to answer front desk questions
- [amharic-speech-recognition](https://github.com/abigiyaayele/amharic-speech-recognition): Whisper small, fine-tuned on 11 hours of Amharic

**The clinic is made up.** This is a learning project, not a tool for a real clinic or for medical questions.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abigiyaayele/clinic-voice-assistant/blob/main/notebooks/clinic_voice_assistant.ipynb)

## How it works

```mermaid
flowchart LR
    A[Your voice] --> B[Whisper<br>speech to text]
    B --> C{Emergency<br>words?}
    C -- yes --> D[Fixed answer:<br>go to a hospital]
    C -- no --> E[Clinic Llama<br>+ clinic facts]
    D --> F[Numbers<br>to words]
    E --> F
    F --> G[Voice model<br>text to speech]
    G --> H[Spoken answer]
```

| Part | English | Amharic |
|---|---|---|
| Speech to text | [Whisper small](https://huggingface.co/openai/whisper-small), not trained further | Whisper small, fine-tuned by me |
| Answer | Llama 3.2 1B Instruct with my LoRA layers | Llama 3.2 1B Amharic Instruct with my LoRA layers |
| Text to speech | [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M), ready-made | [Fine-tuned MMS](https://huggingface.co/natidotnet/mms-tts-amharic-finetuned), ready-made |

The page shows what Whisper heard, so when an answer is wrong you can see which part caused it. You can correct the text and ask again.

## Two problems between the models

**Voices can't read numbers.** The Amharic voice skips digits completely, so "call 555-0100" was spoken as "call". The English voice said "five hundred fifty-five dash…". The notebook now writes numbers as words first.

To check the Amharic voice, a separate [speech recognition model](https://huggingface.co/snapwre/hohe-asr-amharic) listened to it:

| | What it heard |
|---|---|
| Text | የስልክ ቁጥራችን 555-0100 ነው። (Our phone number is 555-0100.) |
| Before | የስልክ ቁጥራችን ነው (Our phone number is.) |
| After | የስልክ ቁጥራችን አምስት አምስት አምስት ዜው አንድ ዜሮ ዜው ነው (The number is there, with two of the zeros misheard.) |

**A small Llama can get emergencies wrong.** The Amharic one told someone with heavy bleeding to book an appointment. So plain code looks for emergency words before Llama sees the question, and gives a fixed answer. For Amharic it compares only consonants, because Whisper often gets the vowel wrong.

## Results

| Check | Result |
|---|---|
| Whisper on the 40 English test questions, read by the Kokoro voice | 0.9% of words wrong |
| Key facts in English answers when questions are typed | 34 of 40 |
| Key facts in answers when questions are spoken | not measured yet |

A computer voice is much clearer than a person in a noisy room, so expect more mistakes with real speech. The last part of the notebook measures the whole chain and times each step.

## Run it

1. Train the English model with the [clinic Llama notebook](https://github.com/abigiyaayele/clinic-assistant-llama), and copy its `clinic-lora-en` folder to `MyDrive/clinic-assistant/` in Google Drive.
2. Open the notebook in Colab with the button above and choose a T4 GPU.
3. Choose **Runtime > Run all**, allow access to Drive, and paste a Hugging Face read token when asked.

For Amharic, also copy `clinic-lora-am` to the same place, keep the trained Whisper in `MyDrive/whisper-amharic/model`, and set `LANGUAGES = ["en", "am"]`.

## Limits

- **The emergency check is only a word list.** On 10 new English sentences it had not seen, the first version caught 3. Those words were added, but it will still miss others, and any words that Whisper hears wrong.
- **Mistakes add up.** If Whisper mishears a word, Llama answers the wrong question.
- **Amharic is much weaker than English.** Whisper gets 44% of Amharic words wrong, about 13 of 30 Amharic answers were right, and the voice is not always clear. Some answers about medicines are unsafe.
- **It has no memory.** Each question is answered on its own.

## Author

[abigiyaayele](https://github.com/abigiyaayele)

Built with Llama. Llama 3.2 is licensed under the Llama 3.2 Community License. Kokoro is shared under Apache 2.0, and the Amharic voice under CC BY 4.0.
