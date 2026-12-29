# Third-party notices

## Privacy-Toggle

OneTap's mic toggle, camera helper service (`helper/`), its named-pipe protocol and the
camera blocker handling are ported from Privacy-Toggle
(https://github.com/azahinhasan/Privacy-Toggle), used under the MIT License:

```
MIT License

Copyright (c) 2026 azahinhasan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## ONNX Runtime and ort

`onetap-vocals` and `onetap-shield` statically link ONNX Runtime (MIT, Microsoft) through
the `ort` crate (MIT or Apache-2.0, pyke.io), and use the DirectML that ships with
Windows. The browser extension ships ONNX Runtime Web (`browser-extension/ort/`, MIT,
Microsoft).

## MediaPipe and the selfie segmenter

The camera bubble's background blur uses MediaPipe Tasks Vision (`@mediapipe/tasks-vision`,
its Wasm included) and the MediaPipe Selfie Segmenter model (`src/assets/models/
selfie_segmenter.tflite`), both by Google LLC under the Apache License 2.0
(<https://www.apache.org/licenses/LICENSE-2.0>). They run on this PC; nothing is sent to Google.

## Voice changer

The voice changer's model is MeanVC2 by ASLP-lab (Apache License 2.0,
<https://github.com/ASLP-lab/MeanVC2>), exported to ONNX. The code that runs it is adapted
from FineVoice Changer (MIT, copyright (c) 2026 FineShare,
<https://github.com/FineVoice/finevoice-changer>), itself ported from Voxel (MIT). The three
voices are averages of several readers of LibriSpeech (CC BY 4.0,
<https://www.openslr.org/12>), so each is nobody's own voice. VB-Cable
(<https://www.vb-cable.com>, VB-Audio, donationware) is not included: OneTap downloads it
from VB-Audio when you ask and opens its own installer.

## Porda AI model

The Shield's people finder (`porda.onnx`) is the Porda AI model by hijam-git
(<https://github.com/hijam-git/Porda-AI>, commit `4e6ddce`), YOLOv4-tiny weights
`porda-19200-lr-0005-909.weights` and `pordav4x3.cfg`, converted to ONNX by
`shield/tools/darknet2onnx.py` without changing the weights. It is licensed under the GNU
Affero General Public License v3.0 (<https://www.gnu.org/licenses/agpl-3.0.html>).
OneTap uses none of Porda AI's code.

## Musicless, Spleeter and SoundTouch JS (the music remover)

The browser extension's music remover (`browser-extension/music/`) is Musicless by
الكتب المُيسّرة (<https://github.com/ieasybooks/musicless>, commit `8c66d98`), MIT License.
The licence texts are in `music/licenses/`, and the changes OneTap made are listed in
`music/SOURCE.md`.

- **Spleeter 2-stem model** (`music/model/spleeter-2stems.onnx`): by Deezer, MIT License.
  It is built from sherpa-onnx's ONNX export (<https://github.com/k2-fsa/sherpa-onnx>)
  by `scripts/spleeter-mask.py`.
- **SoundTouch JS** (`music/third_party/soundtouch/`): Mozilla Public License 2.0. The
  files are unmodified (<https://github.com/cutterbl/SoundTouchJS>).
- **Alexandria font** (`music/fonts/`): SIL Open Font License 1.1.

## UVR-MDX-NET-Voc_FT

The vocal separation model comes from the Ultimate Vocal Remover project
(<https://github.com/Anjok07/ultimatevocalremovergui>, code under MIT), downloaded from
<https://github.com/TRvlvr/model_repo>. That repository publishes no separate licence for
the model weights. Confirm the terms with the authors before selling OneTap.

## Bricolage Grotesque

Heading typeface by Mathieu Triay, SIL Open Font License 1.1.

## yt-dlp and Deno

The Downloads page fetches, on first use, [yt-dlp](https://github.com/yt-dlp/yt-dlp)
(The Unlicense, public domain) and [Deno](https://github.com/denoland/deno) (MIT) from their
GitHub releases. They are not shipped in the installer.

## aria2

File and torrent downloads use [aria2](https://github.com/aria2/aria2) 1.37.0 (GPL-2.0-or-later,
with the OpenSSL exception), fetched on first use from its GitHub release and checked against a
pinned SHA-256. It runs as a separate program; it is not shipped in the installer.

## SVT-AV1 and dav1d

"Make smaller" encodes with SVT-AV1 (BSD 3-Clause Clear, with the Alliance for Open Media
patent licence) and plays AV1 with dav1d (BSD 2-Clause), both inside the FFmpeg build below.

## FFmpeg

The installer bundles an LGPL build of FFmpeg (`ffmpeg.exe`, run as a separate process).
FFmpeg is licensed under the GNU Lesser General Public License v3; source code is available
from https://ffmpeg.org and the build used is https://github.com/BtbN/FFmpeg-Builds.
