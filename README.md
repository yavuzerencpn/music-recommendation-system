# Music Recommendation System

Content-based recommendation project using song text similarity.

## Why I Built This

This project is different from rating-based recommendation systems because it uses song text to find similar songs.

## Workflow

- loaded artist, song, and lyric data
- sampled a workable subset
- converted text into numerical features
- computed similarity between songs
- returned recommendations for sample songs

## Result

The notebook returns similar song recommendations from the lyric dataset.

## What I Learned

I learned that recommendation systems can be built from content similarity, not only from ratings.

## Files

- `music-recommendation-system.ipynb` - project notebook
- `README.md` - project summary
- `requirements.txt` - required Python libraries

## Tools

- Python
- Pandas
- Scikit-learn
- NumPy

## Possible Improvements

- clean lyrics more carefully
- use TF-IDF instead of basic vectors
- add artist filtering
- build a search interface
