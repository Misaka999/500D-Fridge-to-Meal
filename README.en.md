# Fridge-to-Meal

Fridge-to-Meal is a web app that recommends recipes based on the ingredients in your fridge, your serving size, and your dietary preferences.

## Run locally

1. Install Python 3.11 or newer, then install the dependencies from the project root.

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Create a `.env` file in the project root and add your DeepSeek API key.

   ```dotenv
   DEEPSEEK_API_KEY=your_key_here
   ```

3. Start the web app.

   ```bash
   python web_app.py
   ```

4. Open [http://127.0.0.1:8765](http://127.0.0.1:8765), add your ingredients or select **Load example**, then click **Find recipes**.

The default mode uses the included recipe catalogue.

## Run the evaluation

Run these commands from the project root after installing the dependencies and setting `DEEPSEEK_API_KEY` as shown above.

For the full benchmark, [download RecipeNLG](https://huggingface.co/datasets/SandhyaKilari/RecipeNLG_dataset/tree/main), save `RecipeNLG_dataset.csv` in `data/`, and build the local search index.

```bash
python -m agent.tools.recipenlg_store --build
```

Run the full benchmark and the conversation evaluation, then generate the comparison report.

```bash
python -m eval.full_benchmark --output results/final_primary --workers 4
python -m eval.conversation.evaluate --trials 3 --out results/final_conversations
python -m eval.compare_review --full results/final_primary --conversations results/final_conversations --out results/final_review --workers 4
```

The evaluation commands make live model calls and save their outputs under `results/`.
