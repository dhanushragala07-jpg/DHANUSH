# DHANUSH — Telugu Automatic Speech Recognition

> A research and development project focused on building an independent Telugu speech-to-text system that can better recognise regional Telugu dialects.

**Project status:** In progress  
**Primary task:** Telugu speech → Telugu text  
**Dialect focus:** Telangana, Coastal Andhra, and Rayalaseema  
**Team:** 6 members

---

## 1. Project overview

DHANUSH aims to develop a Telugu Automatic Speech Recognition (ASR) system that converts spoken Telugu audio into written Telugu text.

Telugu is spoken across different regions, and the way people speak can vary in pronunciation, vocabulary, grammar, and word usage. A system trained mainly on one variety of Telugu may make more mistakes when it receives speech from another region.

Our project focuses on these three regional dialects:

- **Telangana**
- **Coastal Andhra**
- **Rayalaseema**

The goal is not simply to connect an existing speech-recognition API. We intend to build and train our own ASR pipeline, including the acoustic model, tokenizer, language model, and decoding process. Existing pretrained systems may be used as benchmarks for comparison, but they are not the planned final ASR engine.

## 2. Problem statement

A Telugu ASR system should do more than recognise carefully spoken or standardised Telugu. It should also be evaluated on speech that reflects regional language variation.

Dialect differences can affect both the acoustic patterns in speech and the words or sequences expected by a language model. If the acoustic model or language model does not represent the speaker's dialect well, recognition errors can increase.

DHANUSH will investigate these issues and work towards reducing recognition errors across the three selected Telugu dialects.

## 3. Main objectives

1. Build an independent Telugu speech-to-text pipeline.
2. Work with speech data representing Telangana, Coastal Andhra, and Rayalaseema.
3. Prepare and analyse audio recordings and their corresponding Telugu transcripts.
4. Develop and train an acoustic model rather than relying on a hosted ASR API as the final system.
5. Build a suitable Telugu tokenizer and language model.
6. Implement decoding to generate Telugu text from speech.
7. Measure performance using Word Error Rate (WER) and Character Error Rate (CER).
8. Compare performance across dialects and identify where recognition needs improvement.

## 4. Planned system workflow

The intended high-level pipeline is:

```text
Telugu audio input
       |
       v
Audio preprocessing
       |
       v
Acoustic feature extraction
       |
       v
Trained acoustic model
       |
       v
CTC / attention-based decoding
       |
       +------ Language model support
       |
       v
Predicted Telugu transcript
       |
       v
WER / CER evaluation
```

The system is intended to accept recorded audio first. Microphone or live recording support can be added as the project develops.

## 5. Planned technical approach

The current research direction is an end-to-end neural ASR system.

| Component | Planned approach |
|---|---|
| Programming language | Python |
| Deep learning framework | PyTorch |
| ASR toolkit | ESPnet (under consideration for the training pipeline) |
| Acoustic features | Log-Mel spectrogram features |
| Acoustic model | Conformer-based encoder |
| Decoder | Transformer-based decoder |
| Training objective | Hybrid CTC/Attention |
| Tokenization | Telugu subword tokenizer, with SentencePiece as the current candidate |
| Language model | A separately trained Telugu language model |
| Decoding | CTC/attention decoding with language-model support |

These are the current design choices, not claims of a completed implementation. Model configuration and vocabulary size will be selected through experiments on the data.

### Why this direction?

A Conformer combines convolutional processing with Transformer attention and is a relevant architecture for speech recognition. A hybrid CTC/Attention approach is a research-backed way to train an end-to-end recogniser. Subword tokenization can also help handle the large vocabulary and word formation patterns found in Telugu.

## 6. Dataset and data preparation

The project will require Telugu audio recordings paired with accurate Telugu transcripts and dialect information.

The **CSTD-Telugu corpus** is an identified research dataset candidate because it was collected from native speakers and includes the three regional dialects considered in this project.

Before using any dataset, we will verify:

- Access and download availability
- Usage terms and licensing
- Audio format, sample rate, and recording quality
- Transcript format and consistency
- Dialect labels and speaker metadata
- Available training, validation, and test splits

We will document the exact datasets and splits actually used. Dataset availability and suitability are still to be confirmed; this repository does not claim that the data has already been downloaded or prepared.

## 7. Evaluation

We will evaluate the recogniser using:

- **Word Error Rate (WER):** Measures word-level insertions, deletions, and substitutions.
- **Character Error Rate (CER):** Measures character-level insertions, deletions, and substitutions.

Results should be reported overall and separately for Telangana, Coastal Andhra, and Rayalaseema wherever the test data supports that comparison.

We plan to use the metrics to compare model versions, identify dialect-specific weaknesses, and track improvements. No performance scores are claimed at this stage.

## 8. Research reference

An important starting reference for the dialect-focused part of this project is:

**Yadavalli, Aditya, Ganesh S. Mirishkar, and Anil Kumar Vuppala. (2022).** *Exploring the Effect of Dialect Mismatched Language Models in Telugu Automatic Speech Recognition.* Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies — Student Research Workshop, pages 292–301.

The paper studies Telangana, Coastal Andhra, and Rayalaseema. It reports that using a language model trained on a mismatched dialect can degrade Telugu ASR performance. This motivates our focus on dialect-aware data preparation, language modelling, and evaluation.

## 9. Development roadmap

- [ ] Finalise dataset sources and verify usage terms.
- [ ] Set up the Python, PyTorch, and ASR development environment.
- [ ] Inspect, clean, and prepare audio/transcript pairs.
- [ ] Establish a reproducible baseline ASR model.
- [ ] Train and evaluate the acoustic model.
- [ ] Prepare the Telugu tokenizer and language model.
- [ ] Integrate decoding and language-model support.
- [ ] Evaluate WER and CER overall and by dialect.
- [ ] Analyse errors and experiment with improvements.
- [ ] Build a simple interface for audio upload and transcription.
- [ ] Document experiments, results, and limitations.

## 10. Expected outcome

The expected outcome is a working Telugu speech-to-text prototype with a documented training and evaluation pipeline. It should be possible to provide Telugu audio and obtain a Telugu text transcript, then evaluate how well the system performs across the three target dialects.

The project will also produce experiment records, evaluation metrics, and a comparison of dialect-wise performance. Actual results will be added after implementation and testing.

## 11. Repository structure

The repository will be organised as the implementation takes shape. A possible structure is:

```text
DHANUSH/
├── README.md
├── data/
│   └── README.md
├── configs/
├── src/
│   ├── preprocessing/
│   ├── features/
│   ├── tokenizer/
│   ├── acoustic_model/
│   ├── language_model/
│   └── decoding/
├── scripts/
├── evaluation/
├── experiments/
├── app/
└── requirements.txt
```

This is a proposed structure; folders and modules will be added when their implementations are ready. Dataset files should not be committed until their licence and repository storage suitability have been checked.

## 12. Team

DHANUSH is being developed by a six-member team.

Team member names and responsibilities will be added here once the final allocation is confirmed.

---

**Note:** This repository is under active development. Architecture, datasets, training settings, and results may be updated as experiments progress.
