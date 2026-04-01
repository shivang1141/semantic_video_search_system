# Semantic Video Search System

## What is this?

This project lets you search for videos by typing what you're looking for in plain English. Instead of scrolling through video titles, you just describe what you want to find and it shows you matching videos.

For example:
- "dog playing in the park" → finds all videos with dogs in parks
- "person cooking food" → finds cooking videos
- "car driving on highway" → finds driving videos

## How it works

1. You type a description of what you want to find
2. The AI (CLIP4CLIP) converts your text into a format it can understand
3. It searches a database (Milvus) to find the most similar videos
4. Shows you the top 10 best matches
5. Your clicks get logged so we can learn what works

## Files and folders

- **`sl_search_eng.py`** - The main search application (Streamlit web app)
- **`helpers/`** - Helper functions for:
  - Extracting frames from videos
  - Evaluating search results
  - Database operations (Milvus)
- **`clip-exploration/`** - Experiments and tests with CLIP AI model
- **`query_results/`** - CSV files storing search results
- **`*.ipynb`** - Jupyter notebooks for testing different approaches:
  - Single frame vs multiple frames
  - Different techniques for better results
  - Hyperparameter tuning

## Datasets we use

- **MSRVTT** - Dataset with 1000 videos and captions
  - Full name: MSR-VTT (Microsoft Research Video to Text)
  - Description: A large-scale dataset for open domain video captioning
  - Source: https://www.kaggle.com/datasets/vishnutheepb/msrvtt
  
- **FIRE** - Another video dataset for testing

Videos come with frames and metadata stored in CSV files

## Different search methods we tested

1. **Single Frame** - Uses 1 frame per video (fast but less accurate)
2. **Multi-Frame** - Uses 4 or 8 frames per video (slower but better results)
3. **C4C Technique** - Advanced method with special tuning

## What's in the csv files?

- `MSRVTT_*.csv` - Video metadata and frame information
- `query_results/` - Results from different search experiments
- `fire_benchmark_q_judgements.csv` - Test data for evaluation
- `query_click_logs.json` - Logs of what users clicked on

## Results & Performance

### Summary Metrics

| Method | Recall@10 | mAP | Hit Rate | MRR |
|--------|-----------|-----|----------|-----|
| **C4C on FIRE** | **90.8%** | **68.0%** | **90.8%** | **68.0%** |
| C4C on MSRVTT | 81.4% | 54.6% | 81.4% | 54.6% |
| Single Frame on FIRE | 65.3% | 46.7% | 65.3% | 46.7% |

### Comprehensive Metrics Breakdown

| Method | Recall@1 | Recall@5 | Recall@10 | mAP | NDCG@1 | NDCG@5 | NDCG@10 | MRR | Precision@1 | Precision@5 | Precision@10 |
|--------|----------|----------|-----------|-----|--------|--------|---------|-----|-------------|-------------|-------------|
| **C4C on FIRE** | 57.3% | 82.2% | 90.8% | 68.0% | 57.3% | 70.6% | 73.5% | 68.0% | 57.3% | 16.4% | 9.1% |
| C4C on MSRVTT | 42.6% | 71.6% | 81.4% | 54.6% | 42.6% | 57.8% | 61.0% | 54.6% | 42.6% | 14.3% | 8.1% |
| Single Frame on FIRE | 38.5% | 58.3% | 65.3% | 46.7% | 38.5% | 48.9% | 51.2% | 46.7% | 38.5% | 11.7% | 6.5% |

**Best Performance:** C4C method on FIRE benchmark achieves 90.8% Recall@10 and 68.0% mAP

### Metrics Explained

- **Recall@K** - Percentage of queries where the correct video appears in top K results
- **mAP (Mean Average Precision)** - Considers both correctness and ranking position
- **Hit Rate** - Percentage of queries where any relevant result was found in top 10
- **MRR (Mean Reciprocal Rank)** - Average of 1/rank of first correct result (prioritizes early matches)
- **NDCG@K** - Normalized Discounted Cumulative Gain; measures ranking quality
- **Precision@K** - Out of top K results, how many are correct

## To run the search app

```bash
streamlit run sl_search_eng.py
```

Then open your browser and start searching!

## Requirements

- Python packages: streamlit, towhee, pymilvus, pandas, numpy, opencv
- Milvus database running locally
- CLIP4CLIP model downloaded

---

