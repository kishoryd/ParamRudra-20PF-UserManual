---
icon: material/school
---

# Introduction to fine-tuning

This page explains fine-tuning and takes you from a list of questions and answers to a model you can chat with. Most of the work is done in the dashboard, a web page. Terms are defined in the [Glossary](glossary.md).

## What is fine-tuning?

A language model is a program that has read a huge amount of text and can answer in sentences. It doesn't know *your* subject: your office rules, your product, your way of writing. **Fine-tuning** means showing it examples until it picks them up. ExaAI does this work for you.

```mermaid
flowchart LR
    A["<b>Examples</b><br/>your questions and answers"] --> B["<b>Tokenise</b><br/>turn text into numbers"]
    B --> C["<b>Recipe</b><br/>save your choices"]
    C --> D["<b>Train</b><br/>the model learns"]
    D --> E["<b>Chat</b><br/>try your model"]
```

**Good for:** answering in your style, following a fixed format, handling one subject or language better.

**Not good for:** facts that change every day, or guaranteed correct answers. A model can still be wrong, so check answers that matter.

## Prerequisites

| You need | Where to get it |
|---|---|
| An account on the cluster | [Getting Access](../access.md) |
| A laptop with a web browser and a terminal | Terminal on Mac and Linux, PowerShell on Windows |
| Examples | Your own, or the practice data already on the cluster |
| A model | Already on the cluster, for example Qwen3-14B |

You can't harm other people's work by trying. If a setting is wrong, ExaAI stops and tells you what to fix.

## Step 1: Open the dashboard

**1.** Open a terminal on your laptop and log in. Replace `<user>` with your user name:

```bash
ssh -p 4422 <user>@paramrudra.cdacb.in
```

The cluster asks for your password, a code from your authenticator app and a CAPTCHA.

**2.** You are now typing on the cluster. Run these two lines:

```bash
module load bhaskera/1.0.0
```

```bash
bhaskera-dashboard ray --info
```

**3.** The second line prints a long command that starts with `ssh`. Copy it, open a **second terminal on your laptop**, paste it there and press Enter. Leave that window open while you work.

**4.** In your browser, open <http://localhost:8265>. On the left you see this menu:

![The left menu of the dashboard, with a one-line description of each entry](assets/guide-menu.png){ width="420" }

!!! tip
    Every field has a small **i** next to it. Point at it to see what the field means.

## Step 2: Prepare your examples

!!! note "No examples yet?"
    Skip to [Step 4](#step-4-create-the-recipe) and choose the practice data `nemotron-chat_qwen3-14b`.

Each example is one question and the answer you would like to get. Write them the way you want the model to answer.

| Good examples | Poor examples |
|---|---|
| Correct and complete | Copied without checking |
| Many different questions | The same question many times |
| The same tone throughout | A mix of styles |
| No names, phone numbers or passwords | Private details |

**How many?** 100 is enough to learn the steps. For a model you want to use, aim for 500 or more.

**From a spreadsheet.** Make two columns, with `question` and `answer` in the first row. Save it as `questions.csv` (in Excel, choose *CSV UTF-8*). ExaAI needs a slightly different layout, called **chatml**. This script converts it. Save it as `convert.py` next to your file:

```python title="convert.py"
import csv, json

with open("questions.csv", encoding="utf-8-sig") as src, open("my-questions.jsonl", "w", encoding="utf-8") as out:
    for row in csv.DictReader(src):
        chat = [{"role": "user", "content": row["question"]}, {"role": "assistant", "content": row["answer"]}]
        out.write(json.dumps({"messages": chat}, ensure_ascii=False) + "\n")
```

Run it in that folder with `python3 convert.py` (on Windows, `py convert.py`). You get `my-questions.jsonl`, with one example per line:

```json
{"messages": [{"role": "user", "content": "When is the library open?"}, {"role": "assistant", "content": "The library is open from 9 am to 8 pm, Monday to Saturday."}]}
```

**Upload it.** Open **Datasets**, click **Add dataset**, then **Upload from your computer**.

![Upload a dataset: drop the file, tick hold out, type a name, click Upload](assets/guide-upload.png)

Ticking **Hold out a validation and a test part** keeps a few examples aside. The model never learns from them, so they show whether it really understood. Set both numbers to 5.

**Result:** `my-questions` appears in the Datasets list.

## Step 3: Tokenise

A model reads numbers, not letters. Tokenising turns your text into those numbers. You do it once for each set of examples.

Open **Datasets**, click **More**, then **Tokenize data**.

![Tokenize data: name, Language model, model, your file, chatml, start](assets/guide-tokenise.png)

Leave **Sequence length** empty. Then watch the job under **Jobs**.

**Result:** the job says **Completed**. This usually takes a few minutes once it starts.

## Step 4: Create the recipe

A recipe is your saved list of choices. Open **Training**, click **New training job**, then **Language model**.

![Create recipe, upper part: name, QLoRA + DDP, LoRA, base model](assets/guide-recipe-model.png)

Scroll down for the rest:

![Create recipe, lower part: data, 300 steps, learning rate and rank, Create recipe](assets/guide-recipe-training.png)

| Field | What to choose |
|---|---|
| Training data | The data you tokenised, or `nemotron-chat_qwen3-14b_seq4096_train` for practice |
| Validation data | The part kept aside. For the practice data, the one ending in `_val` |
| How long | 100 steps with about 100 examples; 300 steps for the practice data |
| Everything else | Leave it as it is |

**Result:** the page moves on to **Train** by itself.

## Step 5: Train

![Train: your recipe, 1 node, time limit, Check first, Start](assets/guide-train.png)

**Check first** tests everything without using a GPU. If it reports a problem, it says what to fix. If not, click **Start**.

Your job now waits for a free machine, like standing in a queue. Under **Jobs** you see it move through these stages:

```mermaid
flowchart LR
    Q["<b>Queued</b><br/>waiting for a machine"] --> S["<b>Setting up</b><br/>loading the model"] --> T["<b>Training</b><br/>the model learns"] --> F["<b>Finishing</b><br/>saving the result"]
```

With 300 steps, expect about half an hour after the queue. You can close the browser and the laptop: the job keeps running.

**Is it going well?** Click the job and look at the **loss**. It says how far the model is from your examples.

| You see | It means |
|---|---|
| Loss goes down, then levels off | Good, this is normal |
| Loss moves up and down a little | Normal |
| Loss jumps up and stays high | Create the recipe again with learning rate `5e-5` |
| Eval loss goes up while loss goes down | It is memorising. Use fewer steps or more examples |

**Result:** the job says **Completed**.

## Step 6: Chat with your model

1. Open **Training** and click your run.
2. Click **Chat** in the panel on the right, then **Start**.
3. Loading the model takes about 5 to 8 minutes. Then choose **Open chat** under **Inference**.

Choose **Both** and ask a question. You get two answers side by side: **Tuned** is your model, **Base** is the original. That is the quickest way to see what it learned.

Try questions that are *not* in your examples. When you finish, click **Stop endpoint** so that others can use the machine. It also stops by itself after 2 hours.

## Step 7: Keep it

In the same panel, click **Register** and give your model a name, such as `my-assistant`. You will find it under **Models**.

!!! warning "Files on `/scratch` are temporary"
    On PARAM Rudra, files on `/scratch` that are not accessed for one week are deleted. Keep a copy of your examples on your laptop. The trained add-on of each run is kept with the run in your home folder.

## Next steps

| You want to | Do this |
|---|---|
| Better answers | Add more good examples and repeat steps 2 to 6. This helps more than any setting |
| A score instead of an impression | [Test it on your own questions](homepage.md#test-the-model-on-your-own-questions-and-find-what-to-correct) |
| Pictures, video or sound | [Multimodal](multimodal.md) |
| Your model in an app or on a website | [Evaluate, export and serve](export-and-serve.md) |
| The same steps as commands | [Tutorial](workflow.md) |
| How the cluster works | [Introduction to HPC](hpc-basics.md) |

## Frequently asked questions

??? question "Which model should I choose?"
    Start with **Qwen3-14B**. It is already on the cluster and trains on one machine. For Indian languages, look at the Sarvam models.

??? question "What are QLoRA, DDP, FSDP2, HSDP and Pipeline?"
    Ways to fit a model on the GPUs. Choose **QLoRA + DDP**. The others are for very large models or special cases.

??? question "Does training change the original model?"
    No. ExaAI trains a small add-on, called an adapter, and saves it separately. The original stays as it was.

??? question "Can other people see my data?"
    The dashboard page opens only for you. Your files are in your own folder on the cluster, so its usual file permissions apply. Remove private details before you upload.

??? question "My job stays on Queued. Is something wrong?"
    Usually not. All machines are busy, and the job starts by itself when one is free.

??? question "My job failed. What now?"
    Click it under **Jobs**. The panel says what went wrong and how to fix it. See also [Troubleshooting](troubleshooting.md).

??? question "The run stopped halfway. Do I start again?"
    No. Click the run, then press and hold **Resume** for one second. It goes on from the last saved point.

??? question "The answers did not change. Why?"
    Most often there are too few examples or too few steps. Check that **Tuned** is selected in the chat, then try more examples, or 300 steps instead of 100.

??? question "It repeats my examples word for word."
    It trained too long on too few examples. Use fewer steps or add more varied examples.

??? question "The page at localhost:8265 does not open."
    The second terminal from Step 1 must stay open. If it closed, run the long `ssh` command again.

??? question "How do I stop a job?"
    Click it under **Jobs**, then press and hold **Cancel job** for one second.
