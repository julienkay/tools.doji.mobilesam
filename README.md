# MobileSAM

Segment any object in Unity with [MobileSAM](https://github.com/ChaoningZhang/MobileSAM): point at it, and get its mask. On-device with Unity Inference Engine.

[Asset Store](https://assetstore.unity.com/packages/tools/ai-ml-integration/mobilesam-image-segmentation-270530?aid=1101l3w5RJ&pubref=gh) · [OpenUPM](https://openupm.com/packages/tools.doji.mobilesam/) · [Documentation](https://docs.doji-tech.com/tools.doji.mobilesam/) · [Changelog](tools.doji.mobilesam/CHANGELOG.md) · [More packages](https://www.doji-tech.com/)

https://github.com/user-attachments/assets/b746ae6d-f7e2-4483-904a-74f9a6f49fb9

<sub>The Basic Sample: a left click adds a point on the object, a right click a point on the background.</sub>

## Installation

<details>
<summary>Install from OpenUPM</summary>

1. In **Edit > Project Settings > Package Manager**, add a scoped registry:
   - Name: `OpenUPM`
   - URL: `https://package.openupm.com`
   - Scope: `tools.doji`
2. In **Window > Package Manager**, open **My Registries** and install **MobileSAM**.

Or, with the [OpenUPM CLI](https://openupm.com/docs/getting-started-cli.html): `openupm add tools.doji.mobilesam`

</details>

## Usage

```csharp
using Doji.AI.Segmentation;

var sam = await MobileSAM.CreateAsync();
sam.SetImage(texture);
sam.Predict(new[] { 320f, 240f }, new[] { 1f });   // one point on the object, in pixels
RenderTexture mask = sam.Result;
```

`SetImage` encodes the image once. Each `Predict` then runs only the small mask decoder, so new points give a new mask right away. Label a point 1 for the object or 0 for the background. Box and mask prompts aren't supported yet.

[AI Model Hub](https://github.com/julienkay/tools.doji.model-hub) downloads the encoder and decoder from [julienkay/sentis-MobileSAM](https://huggingface.co/julienkay/sentis-MobileSAM) the first time. See [Getting started](docs/manual/getting-started.md).

## Development

Open `projects/MobileSAM` in Unity to work on the package and run its EditMode tests.

## Acknowledgements

- [MobileSAM](https://github.com/ChaoningZhang/MobileSAM) by Chaoning Zhang, Dongshen Han, Yu Qiao, Jung Uk Kim, Sung-Ho Bae, Seungkyu Lee and Choong Seon Hong: *Faster Segment Anything: Towards Lightweight SAM for Mobile Applications*, 2023.
- [Segment Anything](https://github.com/facebookresearch/segment-anything) by Meta AI, which MobileSAM distills.

---

<sub>Made by [Doji Technologies](https://www.doji-tech.com/)</sub>
