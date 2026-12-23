---
icon: material/book-alphabet
---

# Glossary

Short definitions of the terms used in this documentation. For a guided first run, see [Introduction to fine-tuning](fine-tuning-basics.md).

## The basics

| Word | What it means |
|---|---|
| **Model** | A program that learned from a lot of text and can answer in sentences |
| **Base model** | The original model, before you teach it anything |
| **Tuned model** | The base model together with what it learned from your examples |
| **Fine-tuning** | Teaching an existing model with your own examples |
| **Training** | The work of learning itself. One training session is a **run** |
| **Parameters** | The numbers inside a model. "14B" means 14 billion of them; more needs more memory |
| **Multimodal** | A model that also takes images, video or audio, not only text |
| **Prompt** | What you type to the model |

## Your data

| Word | What it means |
|---|---|
| **Dataset** | Your collection of examples |
| **JSONL** | A text file with one example per line |
| **chatml** | A layout for chat examples: who said what, in order |
| **Token** | A small piece of text, often part of a word. Models read and write tokens |
| **Tokenise** | Turn text into tokens, stored as numbers. The result is also called a **cache** |
| **Tokenizer** | The part of a model that does this. Each model family has its own |
| **Sequence length** | The longest example the model reads, counted in tokens |
| **Training data** | The examples the model learns from |
| **Validation data** | Examples kept aside to check progress during training |
| **Test data** | Examples kept aside for one last check at the end |

## Training

| Word | What it means |
|---|---|
| **Recipe** | A saved list of choices: which model, which data, how long |
| **Step** | One small update of the model, from one batch of examples |
| **Batch** | The group of examples used in one step |
| **Epoch** | One pass through all the training examples |
| **Learning rate** | How big each update is. Too high and it learns badly, too low and it learns slowly |
| **Loss** | How far the model is from your examples. Lower is better |
| **Eval loss** | The same, measured on the validation data |
| **Overfitting** | Memorising the examples instead of learning from them |
| **Checkpoint** | A saved point in the training. A stopped run goes on from there |
| **LoRA** | Training a small add-on and leaving the model itself unchanged |
| **Adapter** | That small add-on: the file a LoRA run produces |
| **Rank** | The size of the add-on. 16 suits most runs |
| **QLoRA** | LoRA with the model squeezed to use less memory |
| **Full fine-tuning** | Changing the whole model. Needs far more memory |
| **DDP, FSDP2, HSDP, Pipeline** | Ways to spread the work over many GPUs. See [Choose a parallelism](parallelism.md) |
| **MoE** | "Mixture of experts": a large model that uses only some of its parts for each token |

## The cluster

| Word | What it means |
|---|---|
| **Cluster** | Many powerful computers working together |
| **Node** | One of those computers |
| **GPU** | The chip that does the heavy work. PARAM Rudra has 2 in each node |
| **Login node** | The computer you arrive on. Use it to prepare and start jobs, not to train |
| **Job** | A piece of work you hand to the cluster |
| **Slurm** | The program that queues the jobs and gives each one its nodes |
| **Partition** | A queue with its own limits on nodes and hours |
| **Module** | A ready-installed program you switch on with `module load` |
| **Run folder** | Your own folder for recipes, logs and results |
| **SSH** | A secure way to work on another computer from yours |

## Using the result

| Word | What it means |
|---|---|
| **Inference** | Using a trained model to get answers |
| **Endpoint, server** | A running model that answers questions |
| **Benchmark** | A set of questions with known answers that gives a model a score |
| **Judge** | A stronger model that compares or marks the answers |
| **Registry** | A list of your trained models with names and versions |
| **Alias** | Your own label for one version, such as `champion` |
| **Export, merge** | Join the add-on and the base model into one complete model |
| **MLflow** | The page that keeps the charts and settings of every run |

## In the log

| Word | What it means |
|---|---|
| **tok/s** | Tokens handled each second. Higher is faster |
| **MFU** | How much of the GPUs' top speed is used. Compare it only between similar runs |
| **OOM** | "Out of memory": the model or batch is too big for the GPU |
| **exit code 0** | Finished without an error |
