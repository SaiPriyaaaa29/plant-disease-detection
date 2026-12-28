# Plant Leaf Disease Detection

Classifies leaf photos into 38 plant/disease classes using
transfer learning (MobileNetV3-Small, PyTorch), with a Gradio demo.

## Results
| Model | Test data | Accuracy |
|---|---|---|
| With augmentation | PlantVillage (controlled photos) | 99.1% |
| With augmentation | PlantDoc (field photos) | 25.4% |
| Fine-tuned with PlantDoc | PlantDoc (field photos) | 58.1% |

## Limitations
- Still wrong on many field photos; not suitable for real diagnosis.
- PlantVillage random split may put the same leaf in train and test.
- PlantDoc class names were matched to PlantVillage classes manually.

## How to run
Open the notebook in Google Colab with a GPU and run the cells in order.

## Data
Datasets are not included in this repository.
- [PlantVillage](https://github.com/spMohanty/PlantVillage-Dataset)
- [PlantDoc](https://github.com/pratikkayal/PlantDoc-Dataset)
