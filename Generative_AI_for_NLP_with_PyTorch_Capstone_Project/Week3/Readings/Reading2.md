# Cheat Sheet: Hugging Face Fine-Tuning Quick Reference

The examples in this cheat sheet support the Hugging Face and manual PyTorch fine-tuning workflow used in the course labs.

| Function, Method, or Object | Description | Code Example |
| --- | --- | --- |
| `AutoTokenizer.from_pretrained()` | Loads the tokenizer associated with a pretrained model checkpoint. | `from transformers import AutoTokenizer`  <br>`model_name = "distilbert-base-uncased"`  <br>`tokenizer = AutoTokenizer.from_pretrained(model_name)` |
| `tokenizer()` — padding and truncation | Converts text into model-ready tensors. Use padding and truncation to create consistent sequence lengths. | `inputs = tokenizer(texts, padding="max_length", truncation=True, max_length=64, return_tensors="pt")` |
| `AutoModelForSequenceClassification.from_pretrained()` | Loads a pretrained model with a classification head. Set `num_labels` to match the task. | `from transformers import AutoModelForSequenceClassification`  <br>`model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)` |
| `DataLoader` | Creates batches of tokenized examples for training or evaluation. | `from torch.utils.data import DataLoader`  <br>`train_loader = DataLoader(train_dataset, batch_size=8, shuffle=True)` |
| `torch.optim.AdamW` | Creates an AdamW optimizer for updating model weights during fine-tuning. | `import torch`  <br>`optimizer = torch.optim.AdamW(model.parameters(), lr=2e-5, weight_decay=0.01)` |
| `get_linear_schedule_with_warmup()` | Creates a learning-rate scheduler for the training loop. | `from transformers import get_linear_schedule_with_warmup`  <br>`total_steps = len(train_loader) * epochs`  <br>`scheduler = get_linear_schedule_with_warmup(optimizer, num_warmup_steps=0, num_training_steps=total_steps)` |
| `model.train()` | Sets the model to training mode before running the training loop. | `model.train()` |
| `model(**batch)` | Runs a forward pass using the tokenized batch. The batch usually includes `input_ids`, `attention_mask`, and `labels`. | `outputs = model(**batch)` |
| `outputs.loss` | Gets the loss value returned by the model when labels are provided. | `loss = outputs.loss` |
| `loss.backward()` / `optimizer.step()` / `scheduler.step()` | Runs backpropagation, updates model weights, and advances the learning-rate scheduler. | `loss.backward()`  <br>`optimizer.step()`  <br>`scheduler.step()` |
| `model.eval()` | Sets the model to evaluation mode before validation or testing. | `model.eval()` |
| `torch.no_grad()` | Disables gradient tracking during evaluation to reduce memory use. | `with torch.no_grad():`  <br>`outputs = model(**batch)` |
| `outputs.logits.argmax(dim=-1)` | Converts model logits into predicted class labels. | `predictions = outputs.logits.argmax(dim=-1)` |

## Author(s)

Harish Pant
