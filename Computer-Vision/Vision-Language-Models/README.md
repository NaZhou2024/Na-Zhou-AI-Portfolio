# Vision Transformers and Vision-Language Models

## Problem Statement

Vision-language models (VLMs) combine visual perception and natural language understanding to perform tasks such as image description, visual question answering, document reading, and accessibility support.

However, these models may produce inaccurate or unsupported information. Evaluating their reliability is essential before deploying them in real-world applications.

## Approach

This project explores a lightweight vision-language model through several practical experiments.

### Vision Transformer Patch Visualization

Divided images into patches to illustrate how transformer-based vision architectures represent visual information.

### Visual Question Answering

Asked questions of varying difficulty to evaluate image understanding and visual reasoning.

### Multi-Task Image Understanding

Used a single VLM to perform different visual tasks through natural language prompts.

### Accessibility Alt Text

Generated image descriptions and examined their suitability for accessibility applications.

### Chart and Document Reading

Created charts with known numerical values and compared model responses against ground truth.

### Hallucination Analysis

Investigated incorrect or unsupported model responses and their potential impact on users.

### Deployment Audit

Evaluated model accuracy, response consistency, and suitability for practical deployment.

## Model and Data Sources

**Model:** SmolVLM-500M-Instruct

https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct

The experiments use a combination of:

- Public sample images
- Self-created charts with known ground truth
- A synthetic receipt generated using Pillow
- Personally captured photographs

Self-created charts and receipts allow model responses to be evaluated against known correct answers.

## Results

### Chart Reading

| Evaluation | Result |
|---|---:|
| Correct answers | 2 out of 4 |
| Accuracy | 50.00% |

The model correctly extracted some chart values but produced incorrect answers for trend interpretation and numerical comparison.

### Deployment Audit

| Evaluation | Result |
|---|---:|
| Highest-value month identification | 3 out of 3 |
| Reliability test with rephrased questions | 1 out of 3 |
| Overall accuracy | 4 out of 6 (66.67%) |

The model's responses changed when the same question was presented using different wording.

### Additional Experiments

#### Bonus B — Receipt Reader

The model correctly extracted both requested values from a synthetic receipt:

| Question | Ground Truth | Model Output |
|---|---:|---:|
| Total amount | $10.50 | $10.50 |
| Bread price | $2.25 | $2.25 |

#### Bonus C — Patch Size Probe

Examined how small visual details appear in a 96-pixel patch grid.

The model failed to identify the color of a small cabin roof, illustrating challenges in recognizing fine visual details.

The displayed patch grid was used for educational visualization and did not directly modify the VLM's internal image processing.

#### Bonus D — Personal Photo Deployment Audit

Evaluated accessibility alt text using three personally captured photographs.

The model identified some visible features but also produced incorrect object descriptions, inconsistent responses, and unsupported visual details.

## Key Findings

- A single VLM can perform multiple visual tasks through prompting.
- Clearly formatted documents may be easier to interpret than complex visual scenes.
- Model responses can be sensitive to question wording.
- Fluent descriptions are not necessarily accurate descriptions.
- Small visual details and numerical reasoning remain challenging.
- Ground truth is essential for objective performance evaluation.

## Deployment Recommendation

The model demonstrated useful capabilities for assisted image understanding and document reading.

However, inconsistent responses and hallucinations limit its suitability for unsupervised deployment.

Human review is recommended, particularly for accessibility descriptions, educational applications, and tasks where incorrect information could mislead users.

The evaluation uses a small set of examples and should not be interpreted as a comprehensive benchmark.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- SmolVLM
- Pillow
- Matplotlib
- Google Colab

## How to Run

1. Open the notebook in Google Colab.
2. Enable a GPU runtime if available.
3. Install the required libraries.
4. Load the pretrained SmolVLM model.
5. Execute the visual question answering, chart reading, hallucination, and deployment audit experiments.
6. Compare model responses against the provided ground truth.

For experiments involving personal photographs, supply the corresponding images or substitute appropriate test images.

## Notebook

[Lab 08 — Vision Transformers and Vision-Language Models](./Lab08_Vision_Transformers_and_VLMs.ipynb)

## Results

Selected model outputs and evaluation results are available in the [results folder](./results/).

## Acknowledgments

This project is based on course-provided laboratory materials and the publicly available SmolVLM model developed by Hugging Face.
