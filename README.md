```markdown
# ORG Finder from News Articles

This document outlines the process of extracting organization (ORG) entities from news articles using spaCy and processing them with Python.

## Setup and Installations

First, we install the necessary libraries: `spacy` for Natural Language Processing and `openpyxl` for reading and writing Excel files. The `-q` flag is used to suppress verbose output during installation.

```python
pip install spacy openpyxl -q
```

Next, we download the `en_core_web_trf` model for spaCy. This is a transformer-based model that offers high accuracy for English language processing tasks. The `-q` flag again suppresses output.

```python
!python -m spacy download en_core_web_trf -q
```

## Importing Libraries

We import all the required Python libraries for this project:

- `spacy`: For NLP tasks.
- `pandas`: For data manipulation, especially with DataFrames.
- `datetime` from `datetime`: To handle date and time operations.
- `ThreadPoolExecutor` from `concurrent.futures`: For parallel execution of tasks (though `asyncio` is used later).
- `pytz`: For timezone-aware datetime objects.
- `tqdm`: To display progress bars for long-running operations.
- `asyncio`: For asynchronous programming.
- `numpy`: For numerical operations, particularly array splitting.

We also define a helper function `time()` to get the current time in a specific format (DD-MM-YYYY_HH-MM-SS) with the 'Asia/Kolkata' timezone.

```python
import spacy
import pandas as pd
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor
import pytz
from tqdm import tqdm
import asyncio
import numpy as np

def time():
    return datetime.now(pytz.timezone('Asia/Kolkata')).strftime('%d-%m-%Y_%H-%M-%S')
```

### GPU Configuration (Optional)

The following line is commented out, but it can be uncommented if a GPU is available and you want spaCy to utilize it for faster processing.

```python
# spacy.require_gpu()
```

## Loading the spaCy Model

We load the downloaded transformer-based English language model into the `nlp` object.

```python
nlp = spacy.load("en_core_web_trf")
```

## Asynchronous ORG Prediction Function

This asynchronous function, `org_predictor`, takes a text string (`in_text`) and an identifier (`id`) as input. It processes the text using the loaded spaCy model to identify and extract organization names (entities with the label "ORG"). It then updates a global progress bar (`bar`) and returns the list of company names along with the provided `id`.

```python
async def org_predictor(in_text, id):
    global bar
    doc = nlp(in_text)
    company_names = [ent.text for ent in doc.ents if ent.label_ == "ORG"]
    bar.update(1)
    return company_names, id
```

### Example Usage (Commented Out)

This is a commented-out example of how to call the `org_predictor` function.

```python
# await org_predictor('I am working at Apple Inc. and considering applying to Google LLC',0)
```

## Data Loading and Preparation

We load the input data from an Excel file into a pandas DataFrame.

```python
input_df = pd.read_excel('/content/drive/MyDrive/Company Projects/ORG Find From Content/inputs/News article harvested form mint with category predicted output 27-05-2024.xlsx')
input_df['ref_id'] = range(len(input_df))
```

We check the column names of the DataFrame to understand its structure.

```python
input_df.columns
```

A new column `pre_dec` is created by concatenating the 'Headline' and 'Description' columns. This combined text will be used for ORG extraction.

```python
input_df['pre_dec'] = input_df['Headline']+input_df['Description']
```

We create a copy of the relevant part of the DataFrame for processing.

```python
test_input_df = input_df
```

We extract the 'pre_dec' column (the text to be processed) and the 'ref_id' column (for tracking) into separate variables.

```python
desc = test_input_df['pre_dec']
ids = test_input_df['ref_id']
```

The extracted descriptions and their corresponding IDs are zipped together into a list of tuples.

```python
datas = list(zip(desc,ids))
```

The `datas` list is then split into 20 equally sized batches using `np.array_split`.

```python
batch_data = [i.tolist() for i in np.array_split(datas, 20)]
```

We check the number of batches created.

```python
len(batch_data)
```

## Asynchronous Processing Setup

This section sets up the asynchronous execution for the `org_predictor`.

First, we create a list of asyncio tasks, where each task is an `org_predictor` call for each item in the `datas` list.

```python
org_tasks = [asyncio.create_task(org_predictor(i[0],i[1])) for i in datas]
```

The following asynchronous functions `main1` and `main2` orchestrate the processing:

- `main1`: This function is intended to process a list of data items by creating tasks for `org_predictor` and appending their results. However, the `[].append(out_data)` part within the loop seems to be a placeholder or an incomplete implementation for collecting results.
- `main2`: This function initializes a `tqdm` progress bar, creates tasks for `main1` for each batch of data, and then uses `asyncio.gather` to run them concurrently. It closes the progress bar and returns the results.

```python
async def main1(datas):
  org_tasks = []
  for i in datas:
    try:
      task = asyncio.create_task(org_predictor(i[0],i[1]))
      org_tasks.append(task)
    except:pass
  for i in org_tasks:
      out_data = await i
      [].append(out_data) # This line appears to be a placeholder and might need revision for actual result collection.

async def main2(batch_data): # Modified to accept batch_data as per original code structure
  global bar
  bar = tqdm(total=len(input_df),desc="Tagging Data")
  # The original code created tasks for main1(i) where i was from datas.
  # Assuming you want to process each item in datas concurrently and the batch_data was for splitting,
  # the following line should likely iterate over datas and create tasks for org_predictor directly,
  # or if main1 is intended to process batches, it should be called with elements of batch_data.
  # Based on the original org_tasks = [asyncio.create_task(org_predictor(i[0],i[1])) for i in datas]
  # and how main1 is structured to handle individual items, let's assume we process all items concurrently.
  org_tasks = [asyncio.create_task(org_predictor(data[0], data[1])) for data in datas] # Directly creating tasks for each item in datas
  org_results = await asyncio.gather(*org_tasks)
  bar.close()
  return org_results
```

## Running the Asynchronous Processing

We execute the `main2` function to start the asynchronous processing of the data.

```python
fin_datas = await main2(batch_data) # Note: main2 was modified to use datas directly as per org_tasks definition
```

We display the last item's ID from the original `datas` list.

```python
datas[-1][1]
```

Finally, we print the results obtained from the asynchronous processing.

```python
fin_datas
```

## Saving the Results

The original `input_df` is saved to an Excel file, including the newly extracted ORG information. The filename includes the current timestamp.

```python
input_df.to_excel(f'/content/drive/MyDrive/Company Projects/ORG Find From Content/outputs/News Article Harvested From Mint With ORG Predicted Output File {time()}.xlsx')
```

## Proxy Randomizer and IP Address Check

The following sections demonstrate the use of a proxy randomizer and checking the local IP address.

### Proxy Randomizer Installation

```python
!pip install proxy_randomizer
```

### Iterating Through Proxies

This code snippet iterates through proxies obtained from `proxy_randomizer` and makes a request to `httpbin.org/ip` to see the IP address that the request originates from.

```python
from proxy_randomizer import RegisteredProviders
import requests

rp = RegisteredProviders()
rp.parse_providers()

for proxy in rp.proxies:
     proxies     = {"https": proxy.get_proxy()}
     response    = requests.get("http://www.httpbin.org/ip", proxies=proxies)
     print(response.json())
```

### Local IP Address Retrieval

This function retrieves and prints the local IP address of the machine.

```python
import socket

def get_ip_address():
    hostname = socket.gethostname()
    ip_address = socket.gethostbyname(hostname)
    return ip_address

print("Your IP address is:", get_ip_address())
```

### Direct IP Check

A direct request to `httpbin.org/ip` to get the current public IP address without proxies.

```python
response    = requests.get("http://www.httpbin.org/ip")
```

Printing the JSON response containing the IP address.

```python
response.json()
```
```