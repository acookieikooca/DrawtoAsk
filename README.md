# DrawtoAsk

We introduce sketch-referred visual question answering, a task in which users refer to an object in a photograph by sketching it without explicitly naming it. The sketch serves as a visual reference for reasoning about the object and its relationships with other objects in the scene.

We construct a dataset covering four question types by pairing photographs and questions from GQA with hand-drawn sketches from QuickDraw, Sketchy and TU-Berlin. Across 11,000 test questions, four large vision-language models (LVLMs) achieve zero-shot accuracies of only 30.1% to 50.1%. Answering these questions requires LVLMs to establish visual correspondences between sketches and photographs and use them for scene reasoning.

We therefore introduce two complementary modules. In the vision encoder, the Sketch Translator aligns sketch features with those of the corresponding object while preserving the original photograph features. In the language model, Sketch-token LoRA helps the model use this alignment to interpret the visual reference and reason about the scene. We train both modules jointly, adapting only sketch tokens while keeping the pretrained backbone frozen.

Trained exclusively on QuickDraw sketches, our method achieves accuracies of 78.8% to 85.4%, outperforming four fine-tuning baselines across all four backbones and three test sets while using 61.2% to 78.5% fewer trainable parameters than standard LoRA. These improvements extend to both drawing styles and object categories unseen during adaptation.



## Source Datasets

Our dataset is constructed by combining photographs and visual questions from GQA with human-drawn sketches from three publicly available sketch datasets: QuickDraw, Sketchy, and TU-Berlin. Together, these datasets provide diverse visual scenes, object categories, and drawing styles for sketch-referred visual question answering.

The original datasets can be downloaded from the following links:

| Dataset | Description | Download |
|---------|-------------|----------|
| **QuickDraw** | Human-drawn sketches collected through Google's Quick, Draw! game. | [Download](https://github.com/googlecreativelab/quickdraw-dataset) |
| **Sketchy** | Hand-drawn sketches with corresponding photographic objects. | [Download](https://patsorn.me/projects/sketchy/) |
| **TU-Berlin** | Human-drawn object sketches covering 250 categories. | [Download](https://huggingface.co/datasets/kmewhort/tu-berlin-png) |
| **GQA** | Real-world photographs, scene graphs, and compositional visual questions. | [Download](https://cs.stanford.edu/people/dorarad/gqa/download.html) |

All original datasets remain subject to their respective licenses and terms of use. Please cite the corresponding original publications when using these datasets.
