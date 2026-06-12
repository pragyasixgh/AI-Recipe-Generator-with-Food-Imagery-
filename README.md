# AI Recipe Generator with Food Imagery
 
## Project Overview
This project is an AI-powered recipe generator that takes a list of ingredients and produces two outputs:
- A written recipe (title, ingredients, instructions)
- An AI-generated photograph of what the finished dish might look like
 
It combines a fine-tuned language model for text generation with a diffusion model for image generation, forming a simple multi‑modal creative pipeline. The aim is to flip the familiar "photo → recipe" idea: given ingredients, generate a plausible recipe and then visualise the result.
 
The work also explores a computational creativity question: is the system truly creative or mainly recombining learned patterns from human-written recipes? In Boden’s terms, this sits within combinatorial creativity—making unfamiliar combinations from familiar culinary building blocks.
 
## How It Works
Pipeline:
1. Ingredient Input
2. GPT-2 Prompt Construction
3. Recipe Text Generation
4. Title Extraction
5. Stable Diffusion Image Generation
6. Display 512×512 food image alongside recipe
 
Use the notebook function `generate_recipe_with_image(ingredients: str, temperature: float = 0.9)` to try it out. Temperature controls the creativity–coherence trade‑off.
 
## Generative Models
- GPT‑2 (fine‑tuned): 124M-parameter autoregressive Transformer, fine‑tuned on ~5,000 RecipeNLG samples (Title, Ingredients, Instructions format). Trained for 3 epochs with Hugging Face Trainer (LR 5e‑5, batch size 4, fp16). Validation loss dropped from 1.832 (epoch 1) to 1.750 (epoch 2).
- Stable Diffusion v1.5 (pre‑trained): RunwayML latent diffusion model used without fine‑tuning. 30 denoising steps, guidance scale 7.5, float16, 512×512 output. Prompt derived from the generated recipe title with a food‑photography style suffix.
 
## Example
Try in the notebook:
```python
generate_recipe_with_image("chicken, lemon, garlic, pasta, olive oil", temperature=0.9)
```
Outputs vary. Baking‑style prompts tended to be more coherent; some savoury prompts yielded incomplete instructions, reflecting dataset balance.
 
## Evaluation (Summary)
- Ritchie’s Criteria (10 recipes, self‑scored):
  - Novelty: 2.5/5
  - Typicality: 3.9/5
  - Quality: 3.1/5
- Ablation: base GPT‑2 vs fine‑tuned GPT‑2 → fine‑tuned stays on‑topic and structured; base model hallucinates ingredients and structure.
- Temperature study: 0.7 coherent; 0.9 balanced; 1.1 more creative but less coherent (hallucinations).
- Loss curves: training 2.169 → 1.744 (epoch 2), validation 1.832 → 1.750; small gap suggests limited overfitting. Lower loss ≠ guaranteed culinary quality.
 
## Value Added
- Fine‑tuning rather than pure prompting (dataset prep, tokenisation, training loop, GPU constraints, loss tracking).
- Multi‑modal chaining (text → image) for a cohesive output.
- Framing within creativity theory (Boden, FACE, Colton) to reflect on authorship and capability level (g‑level processes).
 
## Limitations and Future Work
- Recipe quality varies; some instructions are implausible.
- Improve with more/balanced training data, stronger models, and longer training.
- Add evaluation with independent human raters.
- Enhance prompt engineering for diffusion or try food‑focused diffusion fine‑tuning.
 
## Ethics
RecipeNLG contains scraped web content. Original authors likely did not consent to model training. This mirrors common NLP practice but is ethically relevant and should be acknowledged.
 
## Getting Started
- Open `comp_creativity.ipynb` in Jupyter/Colab.
- Run the setup cells, then call `generate_recipe_with_image("ingredient1, ingredient2, ...", temperature=0.9)`.
 
## License
Specify a license for this project (e.g., MIT) if you intend to share or reuse.
