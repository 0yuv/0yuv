# Yuv

Mathematics and systems. I build biomedical signal pipelines that fit on
microcontrollers, and kernels whose speedup I can prove.

## Repositories

- **[windkessel-sim](https://github.com/0yuv/windkessel-sim)**. An arterial model
  that generates pulse waves with known true pressure, then recovers artery
  stiffness to 9% from shape alone.
- **[qrs-silicon](https://github.com/0yuv/qrs-silicon)**. Stage 1 of an ECG
  pipeline. A heartbeat detector built as a circuit: 93.7% of beats found, 18,133
  logic gates.
- **[ecg-tinyml](https://github.com/0yuv/ecg-tinyml)**. Stage 2. A classifier
  compressed 3.8x to 2,940 bytes for the same microcontroller, at a cost of 0.3
  accuracy points.
- **[bp-cuffless-bench](https://github.com/0yuv/bp-cuffless-bench)**. Cuffless
  blood pressure on unseen people. Error falls from 18 to 5.5 mmHg with one
  calibration reading.
- **[simd-kernels](https://github.com/0yuv/simd-kernels)**. Hand written SIMD
  matrix code, measured honestly: 15.5x faster while data fits in cache, 4.0x once
  it does not.
- **[lockfree-mpmc](https://github.com/0yuv/lockfree-mpmc)**. Lock free queues,
  ThreadSanitizer clean, with the contention measured: 4.9x faster than a lock at
  two threads, 1.3x at eight.
- **[tokenizers-bench](https://github.com/0yuv/tokenizers-bench)**. Tokenizer
  throughput, and an optimization proven to change nothing.
- **[eeg-motor-imagery](https://github.com/0yuv/eeg-motor-imagery)**. Motor
  imagery decoding at 46.6% on unseen subjects, against a 39.1% classical
  baseline.
- **[solubility-gnn](https://github.com/0yuv/solubility-gnn)**. Molecular
  solubility with a graph network: 43% lower error than a fingerprint baseline.
- **[nixos-setup](https://github.com/0yuv/nixos-setup)**. A declarative NixOS and
  Home Manager configuration, with the reason for each choice written down.

## Models

- **[ecg-tinyml-int8](https://huggingface.co/0yuv/ecg-tinyml-int8)**. A 2,940 byte
  beat classifier, with C source that matches the trained model on 200 of 200 test
  beats.
- **[gin-esol](https://huggingface.co/0yuv/gin-esol)**. Solubility prediction at
  0.909 error, 43% lower than the 1.603 fingerprint baseline.
- **[eegnet-bci4-2a](https://huggingface.co/0yuv/eegnet-bci4-2a)**. Motor imagery
  decoding at 46.6% on unseen subjects, against 25% chance.

## Datasets

- **[windkessel-waveforms](https://huggingface.co/datasets/0yuv/windkessel-waveforms)**.
  2,000 pressure waves with the exact parameters that produced them, so a method
  can be scored against a known answer.

## Spaces

- **[windkessel-card](https://huggingface.co/spaces/0yuv/windkessel-card)**. An
  interactive arterial model with presets for stiff arteries, exercise, and
  bradycardia.
- **[ecg-pipeline](https://huggingface.co/spaces/0yuv/ecg-pipeline)**. The five
  heartbeat detector stages running live on a real recording.

## Elsewhere

- Site: [0yuv.com](https://0yuv.com)
- Hugging Face: [@0yuv](https://huggingface.co/0yuv)
