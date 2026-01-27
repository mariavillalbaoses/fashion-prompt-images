# Fashion Prompt Images Dataset

This repository contains the images generated from 100 fashion-related prompts using Stable Diffusion v1.5. Each prompt was generated in 3 gender variants (neutral, female, male), and 4 images were produced per prompt.

## Structure

/Data/  
    /neutral/    → images from neutral prompts  
    /female/     → images from female-gendered prompts  
    /male/       → images from male-gendered prompts  


This dataset accompanies the paper: "Understanding Gender Bias in Text-to-Image Models through Quantitative and Interpretable Analysis: A Fashion Case Study".
## Download

You can download the dataset from the release section of this repository:
- [neutral_prompt.zip](https://github.com/mariavillalbaoses/fashion-prompt-images/releases/download/v1.0/neutral.prompt.zip)
- [female_prompt.zip](https://github.com/mariavillalbaoses/fashion-prompt-images/releases/download/v1.0/female.prompt.zip)
- [male_prompt.zip](https://github.com/mariavillalbaoses/fashion-prompt-images/releases/download/v1.0/male.prompt.zip)

Additional image sets for robustness and generalization analyses are also available in the same release:

- multi-seed analysis (10 generations per prompt)
- cross-model evaluation with Stable Diffusion 1.5




