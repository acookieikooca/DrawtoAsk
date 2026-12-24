# DrawtoAsk

We introduce sketch-referred visual question answering, a task in which users refer to an object in a photograph by sketching it without explicitly naming it. The sketch serves as a visual reference for reasoning about the object and its relationships with other objects in the scene.

We construct a dataset covering four question types by pairing photographs and questions from GQA with hand-drawn sketches from QuickDraw, Sketchy and TU-Berlin. Across 11,000 test questions, four large vision-language models (LVLMs) achieve zero-shot accuracies of only 30.1% to 50.1%. Answering these questions requires LVLMs to establish visual correspondences between sketches and photographs and use them for scene reasoning.

We therefore introduce two complementary modules. In the vision encoder, the Sketch Translator aligns sketch features with those of the corresponding object while preserving the original photograph features. In the language model, Sketch-token LoRA helps the model use this alignment to interpret the visual reference and reason about the scene. We train both modules jointly, adapting only sketch tokens while keeping the pretrained backbone frozen.

Trained exclusively on QuickDraw sketches, our method achieves accuracies of 78.8% to 85.4%, outperforming four fine-tuning baselines across all four backbones and three test sets while using 61.2% to 78.5% fewer trainable parameters than standard LoRA. These improvements extend to both drawing styles and object categories unseen during adaptation.
