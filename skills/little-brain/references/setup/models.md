# Choose the Transcription models

A Transcription model turns the audio into text on this computer. The right model depends on two things: the languages that the person speaks, and the memory of the computer. A wrong choice gives bad text, or stops the server. Thus choose with care, and say why in plain words.

Read `list_settings` and `list_local_models` first. They give the selected model, each model's languages and size, and what is installed. If a model is installed and it works for the person's languages, keep it.

## Choose by the language

Ask for the person's languages first. Then ask which models to install, as one question where the person can pick more than one. Do not offer only the default model: it is not the best model for each language. Put the recommended model first. For each model, give its size from `list_local_models` and one short reason.

| Language | Recommended model | Why |
|---|---|---|
| English, or another of Parakeet's 25 European languages | `parakeet-tdt-0-6b-v3-q8-0` | Fast, with punctuation. |
| Norwegian (Bokmål or Nynorsk) | `nb-whisper-large` | Trained further on Norwegian. It also transcribes English. |
| Another language, or the person is not sure | `whisper-large-v3-turbo`, the default | Good in many languages. |

Read each model's languages from `list_local_models`. Parakeet does not transcribe Norwegian. Parakeet cannot be told the language, and it shows no lines while a Recording records. It writes the text after the Recording. If one model covers all the person's languages, recommend that model.

## Choose the size

Some models come in two sizes: the full size and a smaller size. The smaller size uses roughly one third as much memory. Its text is a little less exact. A model that is too big for the computer stops the server in the middle of a transcription. The size depends on the computer:

| Computer | Size |
|---|---|
| A Mac with Apple Silicon and 16 GB of memory or more | Full size |
| A Mac with Apple Silicon and less than 16 GB | Smaller size |
| A Mac with an Intel processor | Smaller size |
| Linux | Smaller size |

An Intel Mac transcribes on the processor, not on its graphics chip, because the graphics chip gave wrong words. The smaller size saves memory there. Live transcription cannot keep up with `whisper-large-v3-turbo` on an Intel Mac: the lines come 10 to 20 seconds late, or more. Tell the person this before a live session.

If you have a shell, find the computer's processor and memory. On a Mac, use `uname -m` and `sysctl -n hw.memsize`. If you cannot find them, choose the smaller size, because a smaller model that works is better than a full model that stops the server.

The smaller sizes are `whisper-large-v3-turbo-q5-0` and `nb-whisper-large-q5-0`. Parakeet has one size, 669 MB, which fits on each computer in the table.

In a simple setup, choose the size and tell the person at the end, in plain words: “the smaller version, because it fits this computer's memory”. In an advanced setup, ask the person, and recommend the size from the table. Do not say “quantization” to the person. Most people do not know the word.

If the server stopped during a transcription and the model is full size on a computer that the table gives the smaller size, recommend the smaller size.

## Install the models

`memory-server setup` installs only the model that the Transcription setting names. This is `whisper-large-v3-turbo` unless the setting was changed. The person can run it with no more access for you.

To install another model, you need owner access: `manage_local_model` with `install`, then `change_setting` for `models.transcription.model` and `models.transcription.language`. If you do not have owner access, tell the person how to give it. Do not install the default model in place of their choice.

Tell the person the size of each download before it starts. Before you start a download, read the download status. Do not start the same download twice: each model is one or more gigabytes.

## Use more than one model

Only one model transcribes at a time. If the person installs more than one, ask which one transcribes their recordings. If that model can be told the language, set the language to the person's main language. Otherwise keep `auto`.

## A transcription server

A transcription server on another computer can transcribe in place of a model here. Use its configuration and its secure key entry. Before you choose a remote service, tell the person that the audio goes to that server. Do not make a paid endpoint the default without the person's choice.
