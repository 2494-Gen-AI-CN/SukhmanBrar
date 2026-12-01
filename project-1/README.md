# Brand DNA

Brand DNA uses a TensorFlow/Keras CNN to classify sneaker photos as Adidas, Converse, or Nike. A product-image catalog could use the model to suggest a brand label for an incoming photo.

## Dataset

The notebook downloads the public archives for 825 labeled sneaker photos, with 275 per brand. It pools the archives because the publisher's validation archive contains only Nike photos. It groups visually similar images before splitting and resizes them to normalized RGB inputs. [Shoe Classification dataset](https://huggingface.co/datasets/keremberke/shoe-classification)

## Run in Google Colab

1. Open `project_1.ipynb` in Google Colab.
2. Set **Runtime → Change runtime type → Hardware accelerator** to **None**.
3. Select **Runtime → Run all**. The notebook downloads the images, runs the original model selection and evaluation, saves `brand_dna.keras`, and runs the follow-up validation comparisons.

The included outputs were generated on CPU with TensorFlow 2.16.2 and scikit-learn 1.6.1. The split and scores can vary slightly across library versions. The earlier Colab run recorded 48.47% baseline validation accuracy and 47.6% test accuracy.

## Learning-rate experiment and final test

| Model | Adam learning rate | Validation accuracy | Test accuracy |
| --- | ---: | ---: | ---: |
| Baseline CNN (selected) | 0.001 | 49.69% | 48.2% (79 of 164) |
| Lower learning rate CNN | 0.0003 | 47.85% | — |

Lowering Adam’s learning rate from 0.001 to 0.0003 changed validation accuracy from 49.69% to 47.85% (-1.84 percentage points). The most frequent test error was classifying Adidas as Converse, which happened 23 times.

## Follow-up validation comparisons

| Experiment | Validation accuracy | Change vs. baseline | CPU training time |
| --- | ---: | ---: | ---: |
| Baseline | 49.69% | +0.00 pp | 8.8 s |
| Dropout | 49.08% | -0.61 pp | 10.3 s |
| Mild rotation | 46.63% | -3.07 pp | 9.3 s |
| Higher resolution | 49.69% | +0.00 pp | 16.1 s |
| All three combined | 44.79% | -4.91 pp | 17.5 s |

The **64 × 64 baseline** and **96 × 96 variant** tied at **49.69%** validation accuracy. The larger model took 16.1 seconds to train, compared with 8.8 seconds for the baseline. Dropout, rotation, and the combined configuration scored lower. The baseline is the final model because it matched the best validation accuracy with a smaller input and a shorter training time.
