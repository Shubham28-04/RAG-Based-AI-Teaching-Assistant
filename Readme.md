# How to use this RAG AI Teaching assistant on your own data
## Step 1 - Collect your videos
Move all your video files to the videos folder

## Step 2 - Convert to mp3
Convert all the video files to mp3 by ruunning video_to_mp3

## Step 3 - Convert mp3 to json 
Convert all the mp3 files to json by ruunning mp3_to_json

## Step 4 - Convert the json files to Vectors
Use the file preprocess_json to convert the json files to a dataframe with Embeddings and save it as a joblib pickle

## Step 5 - Prompt generation and feeding to LLM

Read the joblib file and load it into the memory. Then create a relevant prompt as per the user query and feed it to the LLM

## Note 

 This project uses MP3 audio files as input instead of full video files to optimize performance and reduce computational overhead. Converting videos to audio can be resource-intensive and requires higher processing power and storage, so working directly with audio files ensures faster and more efficient execution. Additionally, certain API-based processing steps may incur costs; to minimize expenses, pre-converted MP3 files are used directly, streamlining the workflow while maintaining the core functionality of the system.

