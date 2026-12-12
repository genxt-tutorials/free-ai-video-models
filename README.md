# Free AI video models on Google Colab

Notebooks from the Genxt Tutorials video **"MiniMax H3 vs LTX-2.5 vs SANA-Video 2.5 vs Kandinsky 6"**. Each one runs
one model with the settings used in the video for five-second clips with sound. We tested the fast 10-step
Kandinsky Pro distilled model at 480p. Its results are specific to that version.
Pick one of our 14 test prompts (10 text-to-video, 4 image-to-video with our start pictures) or write your own.

| Model | Maker | Makes | Open |
|---|---|---|---|
| MiniMax H3 | MiniMax | video + sound, from text or a picture | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/minimax_h3_colab.ipynb) |
| LTX-2.5 | Lightricks | video + sound, from text or a picture | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/ltx25_colab.ipynb) |
| SANA-Video 2.5 | NVIDIA | video + sound, from text | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/sana_video25_colab.ipynb) |
| Kandinsky 6.0 Pro (distilled) | Kandinsky Lab | video + sound, from text or a picture | [Open in Colab](https://colab.research.google.com/github/genxt-tutorials/free-ai-video-models/blob/main/kandinsky6_colab.ipynb) |

## Before you start: three limits

1. **A paid Colab plan with an 80-96 GB card** (A100 80 GB with High-RAM on, H100, or G4). The free T4 is far too
   small for any of these models. Each notebook checks the card and stops if it is too small.
2. **MiniMax H3 and SANA-Video 2.5 stop themselves in the US, the EU, the UK and South Korea.** H3's licence does not
   allow use there, and SANA makes its sound with H3's audio part. Colab machines can be in any country, so cell 2
   checks where yours is. Check the terms for your own location too. If the check stops, disconnect and delete the runtime.
3. **LTX-2.5 needs your own free Hugging Face token.** Sign in at huggingface.co, click "Agree and access" on
   [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) and
   [its detailing add-on](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler), make a Read
   token, and add it in Colab as a secret named `HF_TOKEN` (key icon in the left bar, switch "Notebook access" on).

## How

Open a notebook, Runtime > Change runtime type > A100 (High-RAM on) or G4, then Runtime > Run all. The model files
download on the first run (40-130 GB, a few minutes on Colab). For more clips, change cell 1 and run the cells it
names again. Save each clip before starting another.

**The GPU keeps using compute units after Run all.** Once your downloads finish, tick the box in the last
cell and run that cell alone. You can also use Runtime > Disconnect and delete runtime at any time.

These notebooks do not mount Google Drive. The browser downloads your clip to your computer.
Prompts and any pictures you upload are processed on Google's Colab machines.

## Privacy

Keep your token in Colab Secrets. Never paste it into a cell. Before sharing your own copy, remove
personal prompts and clear all outputs, including picture and video previews.
MiniMax and SANA use ipinfo.io or ipapi.co to check the country of the Colab machine using its public IP.

## Files

- `*_colab.ipynb`: the four notebooks.
- `prompts.json`: our 14 tests: the brief, the spoken line, and each model's prompt written to its makers' guide.
- `start/`: the start pictures of the four image-to-video tests (made for this test with ChatGPT).

## Licences

The notebooks are free to use. Each model has its own licence: MiniMax H3 Community Licence (not in the US, EU, UK or
South Korea), LTX-2.x Community License (free under US$10M yearly revenue), SANA-Video 2.5 Apache 2.0 (plus H3's
licence for its sound part), Kandinsky 6 MIT. Read each model's page before using its clips commercially.
